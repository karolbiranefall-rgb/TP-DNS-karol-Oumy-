# Rapport TP – DNS partie 2 : BIND9 primaire et secondaire, Kea, TSIG

**Karol Birane Fall et Khadijatou Oumy Traoré – L3 GLSI – 16 décembre 2026**

| | |
|---|---|
| **Établissement** | DGI-ESP / UCAD |
| **Classe** | L3 GLSI |
| **Module** | Services Réseaux Avancés – Chapitre DNS (suite du TP) |
| **Enseignant** | Dr. GUEYE |
| **Binôme** | Karol Birane Fall et Khadijatou Oumy Traoré |
| **Année** | 2026-2027 |

---

## Présentation

Cette suite du TP DNS (« Suite-TPDNS ») met en place un vrai service DNS de réseau local, dans le domaine `groupe37.lab` (réseau `192.168.37.0/24`). Les étapes réalisées :

1. **Cache récursif** : BIND9 sur `ns1`, avec un redirecteur et une ACL limitée au LAN.
2. **Zone directe** : enregistrements SOA, NS, A, CNAME, MX et TXT, puis connexion par nom en SSH et noVNC.
3. **Zone inverse** : enregistrements PTR, testés avec `dig -x`.
4. **Intégration Kea** : le serveur DHCP distribue les serveurs DNS et le domaine.
5. **Serveur secondaire** : `ns2` copie les zones de `ns1` (transfert, notify, propagation), avec un test de panne de `ns1`.
6. **Sécurisation** : clé TSIG pour les transferts, version de BIND masquée, filtrage du port 53 et analyse des journaux.

Toutes les étapes ont abouti. Le rapport détaille aussi les contraintes du binôme et les problèmes rencontrés en chemin, avec leur cause et leur solution.

---

## Contraintes et choix d'organisation

### Les contraintes de départ

| Contrainte | Conséquence |
|---|---|
| Le binôme travaille **à distance** : Karol et Oumy ne sont pas au même endroit | Les machines ne sont pas sur le même réseau physique |
| L'énoncé demande **5 machines** (ns1, ns2, dhcp, srv-web, client1) | Nous n'avions pas 5 ordinateurs |
| Machine de Karol : MacBook Air M1, **8 Go de RAM**, disque presque plein (VM Ubuntu à 92-99 % d'occupation) | Impossible d'ajouter plusieurs VM chez Karol |
| Aucun numéro de groupe attribué | Numéro choisi librement : **X = 37** (`groupe37.lab`, `192.168.37.0/24`) |
| Partie DHCP : un client sans adresse envoie son DHCPDISCOVER en **broadcast** (`255.255.255.255`) | Il faut un réseau commun de **niveau 2** (Ethernet), pas seulement un VPN IP |

### Pourquoi ZeroTier et pas Tailscale

Nous avions utilisé **Tailscale** pour le TP SSH. Tailscale est un VPN de **niveau 3** (IP) : il ne transporte pas le broadcast, donc le DHCPDISCOVER de client1 n'aurait jamais atteint Kea. **ZeroTier** crée un réseau Ethernet virtuel de **niveau 2** : les machines se comportent comme si elles étaient branchées sur le même switch, et le broadcast passe. ZeroTier est gratuit jusqu'à 10 appareils.

### Répartition des rôles : 3 VM pour 5 machines

ZeroTier permet de donner **plusieurs adresses IP à une même machine**. Chaque rôle de l'énoncé garde donc sa propre adresse, et les tests se passent comme avec 5 machines :

| VM | Utilisée par | Système | Rôles et adresses |
|---|---|---|---|
| VM Ubuntu `karolfall` (UTM, Mac M1) | Karol | Ubuntu 26.04.1 LTS (aarch64), BIND 9.20.24, Kea | **ns2** 192.168.37.11 · **dhcp** 192.168.37.5 · **srv-web** 192.168.37.20 |
| VM `ErenUbuntu` | Oumy | Ubuntu, BIND 9.20.11 | **ns1** 192.168.37.10 |
| VM `client` | Oumy | Ubuntu (Apple Virtualization) | **client1**, adresse reçue de Kea |

La VM de Karol porte trois rôles parce qu'elle avait déjà Kea (TP DHCP), SSH et noVNC (TP VNC) et BIND9 (partie 1). Oumy, qui disposait de deux VM, a pris le serveur primaire et le client.

```
                     Réseau ZeroTier "groupe37-lab" (niveau 2)
                     192.168.37.0/24 – interface ztxoofily7
   ┌──────────────────────────────┬──────────────────────────────┐
   │                              │                              │
 VM de Karol                  VM1 d'Oumy                     VM2 d'Oumy
 ns2      192.168.37.11       ns1  192.168.37.10             client1
 dhcp     192.168.37.5        (BIND9 primaire)               192.168.37.100
 srv-web  192.168.37.20                                      (reçue de Kea)
 (BIND9 secondaire, Kea, SSH, noVNC)
```

---

## Partie A – Le réseau commun ZeroTier

Karol a créé un compte sur ZeroTier Central, une organisation `TP-DNS-Karol-Oumy` et un réseau `groupe37-lab` (ID `633e31d8a265f7bd`). Dans les réglages du réseau, le sous-réseau par défaut a été remplacé par `192.168.37.0/24` et l'**attribution automatique d'adresses a été désactivée** : les serveurs ont des adresses fixes, et client1 doit recevoir la sienne de Kea, pas de ZeroTier.

![Figure 1 – Sous-réseau 192.168.37.0/24, attribution automatique désactivée](images/figure-1.png)

*Figure 1 – Sous-réseau 192.168.37.0/24, attribution automatique désactivée*

Chaque VM installe ZeroTier puis rejoint le réseau :

```bash
curl -s https://install.zerotier.com | sudo bash
sudo zerotier-cli join 633e31d8a265f7bd
sudo zerotier-cli info
```

`200 join OK` signifie que la demande est envoyée. `zerotier-cli info` donne l'identifiant de la machine (10 caractères), qui permet de la reconnaître dans l'interface web.

![Figure 2 – VM de Karol : join et identifiant 74ff1ef141](images/figure-2.png)

*Figure 2 – VM de Karol : join et identifiant 74ff1ef141*

![Figure 3 – VM1 d'Oumy (ns1) : identifiant 114c9ca81b](images/figure-3.png)

*Figure 3 – VM1 d'Oumy (ns1) : identifiant 114c9ca81b*

![Figure 4 – VM2 d'Oumy (client1) : identifiant 9b6329f76b](images/figure-4.png)

*Figure 4 – VM2 d'Oumy (client1) : identifiant 9b6329f76b*

Karol a ensuite autorisé les trois machines et leur a donné leurs adresses dans « Managed IPs ». client1 n'en reçoit **aucune** :

![Figure 5 – Les trois membres autorisés et leurs adresses](images/figure-5.png)

*Figure 5 – Les trois membres autorisés et leurs adresses*

Dans les VM, l'interface `ztxoofily7` porte bien les adresses choisies. Sur la VM de Karol, une deuxième interface ZeroTier (`ztfl6bpjyp`), sans adresse IPv4, correspond à un autre réseau ZeroTier et n'intervient pas dans le TP.

![Figure 6 – VM de Karol : .5, .11 et .20 sur ztxoofily7](images/figure-6.png)

*Figure 6 – VM de Karol : .5, .11 et .20 sur ztxoofily7*

![Figure 7 – VM1 d'Oumy : 192.168.37.10 sur ztxoofily7](images/figure-7.png)

*Figure 7 – VM1 d'Oumy : 192.168.37.10 sur ztxoofily7*

Test entre ns1 et ns2 :

```bash
ping -c 4 192.168.37.11
```

Le **TTL de 64** montre qu'aucun routeur n'est traversé : les deux VM sont bien dans le même réseau de niveau 2. Les temps de 20 à 70 ms et la perte du premier paquet sont normaux : le trafic passe par Internet, entre deux lieux différents, et le premier paquet sert à établir la liaison directe.

![Figure 8 – Ping de ns1 vers ns2](images/figure-8.png)

*Figure 8 – Ping de ns1 vers ns2*

Le pare-feu `ufw` de la VM de Karol était actif depuis le TP DHCP. Les règles nécessaires au TP ont été ajoutées : ZeroTier (9993/udp), SSH et DNS depuis le LAN, et le port 67 de Kea sur l'interface ZeroTier.

```bash
sudo ufw allow 9993/udp
sudo ufw allow from 192.168.37.0/24 to any port 22 proto tcp
sudo ufw allow from 192.168.37.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.37.0/24 to any port 53 proto tcp
sudo ufw allow in on ztxoofily7 to any port 67 proto udp
```

![Figure 9 – Règles ufw de la VM de Karol (règles 7 à 11 ajoutées pour le TP)](images/figure-9.png)

*Figure 9 – Règles ufw de la VM de Karol (règles 7 à 11 ajoutées pour le TP)*

---

## Étape 1 – Cache récursif sur ns1

Sur ns1, `/etc/bind/named.conf.options` :

```
acl "lan" {
    127.0.0.1;
    192.168.37.0/24;
};

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.37.10; };
    listen-on-v6 { none; };
    allow-query { lan; };
    recursion yes;
    allow-recursion { lan; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    dnssec-validation auto;
};
```

| Réglage | Rôle |
|---|---|
| `acl "lan"` | Liste des adresses autorisées : la machine elle-même et le réseau du TP |
| `allow-query`, `allow-recursion` | Seul le LAN peut interroger le serveur |
| `forwarders` + `forward only` | Le **redirecteur** de l'énoncé : les noms inconnus sont demandés à 8.8.8.8 ou 1.1.1.1 |
| `listen-on` | Écoute sur la boucle locale et sur l'adresse de ns1 |

![Figure 10 – named.conf.options de ns1](images/figure-10.png)

*Figure 10 – named.conf.options de ns1*

`named-checkconf` ne signale aucune erreur et le service redémarre :

![Figure 11 – named actif sur ns1](images/figure-11.png)

*Figure 11 – named actif sur ns1*

### Test du cache

La même requête est lancée deux fois :

```bash
dig @192.168.37.10 www.ucad.sn
```

| | Query time | TTL |
|---|---|---|
| 1re requête | **194 ms** | 21600 |
| 2e requête (56 s plus tard) | **0 ms** | 21544 |

La première fois, ns1 interroge les redirecteurs. La seconde, la réponse sort du **cache** : le temps tombe à 0 ms, et le TTL a diminué de 56 secondes, le temps écoulé entre les deux requêtes.

![Figure 12 – Première requête : 194 ms](images/figure-12.png)

*Figure 12 – Première requête : 194 ms*

![Figure 13 – Deuxième requête : 0 ms, réponse tirée du cache](images/figure-13.png)

*Figure 13 – Deuxième requête : 0 ms, réponse tirée du cache*

### Test de l'ACL

Une requête est envoyée depuis l'adresse de la carte NAT de la VM (`192.168.65.5`), qui n'est pas dans le LAN du TP :

```bash
dig @192.168.37.10 -b 192.168.65.5 www.ucad.sn
```

Réponse : **`status: REFUSED`**, avec `EDE: 18 (Prohibited)`. L'ACL bloque bien ce qui ne vient pas du LAN.

![Figure 14 – REFUSED pour une adresse hors du LAN](images/figure-14.png)

*Figure 14 – REFUSED pour une adresse hors du LAN*

---

## Étape 2 – Zone directe

Déclaration dans `/etc/bind/named.conf.local` de ns1 :

```
zone "groupe37.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe37.lab";
};
```

Fichier de zone `/etc/bind/zones/db.groupe37.lab` (version finale) :

```
$TTL 86400
@   IN  SOA  ns1.groupe37.lab. admin.groupe37.lab. (
        2026121602 ; Serial (AAAAMMJJnn)
        3600       ; Refresh
        900        ; Retry
        604800     ; Expire
        86400 )    ; Negative cache TTL

; Serveurs de noms
@        IN  NS     ns1.groupe37.lab.
@        IN  NS     ns2.groupe37.lab.

; Messagerie et texte libre
@        IN  MX 10  srv-web.groupe37.lab.
@        IN  TXT    "TP DNS groupe37 - Karol Birane Fall et Oumy Traore"

; Machines fixes
ns1      IN  A      192.168.37.10
ns2      IN  A      192.168.37.11
dhcp     IN  A      192.168.37.5
srv-web  IN  A      192.168.37.20

; Alias vers srv-web
ssh      IN  CNAME  srv-web
novnc    IN  CNAME  srv-web
www      IN  CNAME  srv-web
```

| Type | Rôle dans la zone |
|---|---|
| SOA | Identité de la zone. Le **serial** (format AAAAMMJJnn) doit augmenter à chaque modification |
| NS | Les deux serveurs DNS de la zone : ns1 et ns2 |
| A | Nom vers adresse IPv4, pour les 4 machines fixes |
| CNAME | Alias : `ssh` et `novnc` (et `www`, ajouté à l'étape 5) renvoient vers `srv-web` |
| MX | Serveur de messagerie, priorité 10. Il pointe vers un nom qui a un A, jamais vers un CNAME |
| TXT | Texte libre, avec les noms du binôme |

La première version du fichier (serial 2026121601) est visible ci-dessous. Elle contenait par erreur **deux fois l'en-tête** (`$TTL`, SOA et NS), à cause d'un double collage dans nano. BIND l'acceptait parce que les deux SOA étaient identiques. L'erreur n'est apparue qu'à l'étape 5, au changement du serial (voir « Difficultés »).

![Figure 15 – Fichier de zone, première partie](images/figure-15.png)

*Figure 15 – Fichier de zone, première partie*

![Figure 16 – Fichier de zone, suite](images/figure-16.png)

*Figure 16 – Fichier de zone, suite*

Validation :

```bash
sudo named-checkzone groupe37.lab /etc/bind/zones/db.groupe37.lab
sudo named-checkconf -z
sudo systemctl restart named
```

`named-checkzone` affiche `loaded serial 2026121601` puis `OK`. Les zones `tp.local` et `1.168.192.in-addr.arpa`, listées par `named-checkconf -z`, viennent d'un exercice précédent fait sur cette VM et n'interfèrent pas.

![Figure 17 – Validation de la zone](images/figure-17.png)

*Figure 17 – Validation de la zone*

### Tests avec dig

Dans chaque réponse complète, le flag **`aa`** (authoritative answer) apparaît : ns1 fait autorité sur la zone.

```bash
dig @192.168.37.10 srv-web.groupe37.lab
dig @192.168.37.10 ssh.groupe37.lab
dig @192.168.37.10 groupe37.lab TXT +short
dig @192.168.37.10 groupe37.lab NS +short
```

![Figure 18 – Enregistrement A de srv-web, flag aa](images/figure-18.png)

*Figure 18 – Enregistrement A de srv-web, flag aa*

![Figure 19 – ssh est un CNAME vers srv-web](images/figure-19.png)

*Figure 19 – ssh est un CNAME vers srv-web*

![Figure 20 – Enregistrement TXT](images/figure-20.png)

*Figure 20 – Enregistrement TXT*

![Figure 21 – Les deux serveurs NS](images/figure-21.png)

*Figure 21 – Les deux serveurs NS*

L'enregistrement **MX** (`10 srv-web.groupe37.lab.`) apparaît dans le transfert complet de la zone, à la figure 43.

### Connexion par nom en SSH et noVNC

Sur srv-web (VM de Karol), un compte `oumy` a été créé (`sudo adduser oumy`). Le serveur VNC (écran `:2`, port 5902) et noVNC (`websockify --web /opt/noVNC 6080 localhost:5902`) tournaient déjà depuis le TP VNC. Ils écoutent seulement sur `127.0.0.1`, ce qui oblige à passer par un tunnel SSH.

Sur ns1, Oumy a indiqué ns1 comme DNS de l'interface ZeroTier :

```bash
sudo resolvectl dns ztxoofily7 192.168.37.10
sudo resolvectl domain ztxoofily7 groupe37.lab
resolvectl status ztxoofily7
```

![Figure 22 – ns1 utilisé comme DNS sur l'interface ZeroTier](images/figure-22.png)

*Figure 22 – ns1 utilisé comme DNS sur l'interface ZeroTier*

Connexion SSH **par nom** : l'alias `ssh.groupe37.lab` mène à srv-web (invite `oumy@karolfall`).

```bash
ssh oumy@ssh.groupe37.lab
```

![Figure 23 – Connexion SSH par nom](images/figure-23.png)

*Figure 23 – Connexion SSH par nom*

noVNC par tunnel SSH, via l'alias `novnc.groupe37.lab` :

```bash
ssh -L 6080:localhost:6080 oumy@novnc.groupe37.lab
```

Puis, dans le navigateur de ns1 : `http://localhost:6080/vnc.html`. Le bureau de srv-web (`karolfall:2`) s'affiche.

![Figure 24 – Tunnel SSH vers novnc.groupe37.lab](images/figure-24.png)

*Figure 24 – Tunnel SSH vers novnc.groupe37.lab*

![Figure 25 – Bureau de srv-web dans noVNC](images/figure-25.png)

*Figure 25 – Bureau de srv-web dans noVNC*

---

## Étape 3 – Zone inverse

La zone inverse donne le nom à partir de l'adresse. Son nom s'écrit avec les trois premiers octets à l'envers : `37.168.192.in-addr.arpa`.

```
zone "37.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.192.168.37";
};
```

![Figure 26 – Fichier de zone inverse : un PTR par machine fixe](images/figure-26.png)

*Figure 26 – Fichier de zone inverse : un PTR par machine fixe*

![Figure 27 – Validation de la zone inverse](images/figure-27.png)

*Figure 27 – Validation de la zone inverse*

```bash
dig @192.168.37.10 -x 192.168.37.20
for ip in 10 11 5; do dig @192.168.37.10 -x 192.168.37.$ip +short; done
```

![Figure 28 – dig -x 192.168.37.20 : srv-web.groupe37.lab](images/figure-28.png)

*Figure 28 – dig -x 192.168.37.20 : srv-web.groupe37.lab*

![Figure 29 – Les trois autres PTR](images/figure-29.png)

*Figure 29 – Les trois autres PTR*

---

## Étape 4 – Intégration Kea

Sur la VM de Karol (rôle dhcp), l'ancienne configuration du TP DHCP a été sauvegardée (`kea-dhcp4.conf.tp-dhcp`), puis remplacée par :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "ztxoofily7/192.168.37.5" ]
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 37,
        "subnet": "192.168.37.0/24",
        "pools": [ { "pool": "192.168.37.100 - 192.168.37.150" } ],
        "option-data": [
          { "name": "domain-name-servers", "data": "192.168.37.10, 192.168.37.11" },
          { "name": "domain-name", "data": "groupe37.lab" },
          { "name": "domain-search", "data": "groupe37.lab" }
        ]
      }
    ]
  }
}
```

| Réglage | Rôle |
|---|---|
| `ztxoofily7/192.168.37.5` | Kea écoute sur l'interface ZeroTier et répond avec l'adresse du rôle dhcp |
| `domain-name-servers` (option 6) | Les deux serveurs DNS : ns1 puis ns2 |
| `domain-name` (option 15) | Le domaine du réseau |
| `domain-search` (option 119) | Le domaine ajouté aux noms courts (`ping srv-web`) |
| Pas d'option `routers` | Le réseau ZeroTier n'a pas de passerelle ; client1 garde sa carte NAT pour Internet |

Le fichier est protégé (lecture réservée à root), d'où le `sudo cat`. Comme au TP DHCP, le test de syntaxe se lance sous le compte `_kea` à cause d'AppArmor.

![Figure 30 – Configuration Kea](images/figure-30.png)

*Figure 30 – Configuration Kea*

```bash
sudo -u _kea kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

Le test indique `listening on address 192.168.37.5, on interface ztxoofily7`. Le service est actif, et ses journaux montrent déjà l'offre et l'attribution d'un bail à 16:46:24.

![Figure 31 – Test de syntaxe et service Kea actif](images/figure-31.png)

*Figure 31 – Test de syntaxe et service Kea actif*

### Vérification sur client1

```bash
sudo dhclient -v ztxoofily7
```

Le cycle **DORA** complet passe par le réseau ZeroTier : DHCPDISCOVER en broadcast, DHCPOFFER de `192.168.37.100` par `192.168.37.5` (Kea), DHCPREQUEST, DHCPACK. client1 obtient `192.168.37.100`, la première adresse du pool, avec un renouvellement prévu après environ 900 s (T1).

![Figure 32 – Cycle DORA sur client1](images/figure-32.png)

*Figure 32 – Cycle DORA sur client1*

Kea est configuré pour envoyer les options DNS (6, 15 et 119). Sur Ubuntu, `dhclient` est un client ancien qui ne transmet plus ces options à `systemd-resolved`. Elles ont donc été appliquées avec `resolvectl` (voir « Difficultés »).

![Figure 33 – DNS du réseau appliqués sur l'interface ZeroTier de client1](images/figure-33.png)

*Figure 33 – DNS du réseau appliqués sur l'interface ZeroTier de client1*

Le **nom court** fonctionne : `srv-web` est complété en `srv-web.groupe37.lab`.

```bash
ping -c 3 srv-web
```

![Figure 34 – ping srv-web avec le nom court](images/figure-34.png)

*Figure 34 – ping srv-web avec le nom court*

---

## Étape 5 – Serveur secondaire ns2

### Sur ns1 : autoriser et prévenir ns2

```
zone "groupe37.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe37.lab";
    allow-transfer { 192.168.37.11; };
    also-notify { 192.168.37.11; };
    notify yes;
};
```

Le même bloc a été appliqué à la zone inverse. `allow-transfer` dit qui a le droit de copier la zone, et `notify` prévient ns2 dès qu'elle change.

![Figure 35 – Zones de ns1 avec allow-transfer et notify](images/figure-35.png)

*Figure 35 – Zones de ns1 avec allow-transfer et notify*

### Sur ns2 : zones secondaires

La configuration de la partie 1 (`polytech.local`) a été sauvegardée (`named.conf.*.partie1`). Les options de ns2 reprennent celles de ns1, avec `listen-on { 127.0.0.1; 192.168.37.11; };` et deux lignes en plus, expliquées dans « Difficultés » :

```
    transfer-source 192.168.37.11;
    notify-source 192.168.37.11;
```

`named.conf.local` de ns2 :

```
zone "groupe37.lab" {
    type secondary;
    primaries { 192.168.37.10; };
    file "db.groupe37.lab";
};

zone "37.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.37.10; };
    file "db.192.168.37";
};
```

ns2 n'a aucun fichier de zone à écrire : il les reçoit de ns1. Le journal montre deux transferts réussis : **12 enregistrements** pour `groupe37.lab` et **8** pour la zone inverse, serial 2026121601.

![Figure 36 – Transferts réussis vers ns2](images/figure-36.png)

*Figure 36 – Transferts réussis vers ns2*

### Propagation d'une modification

Sur ns1, l'alias `www IN CNAME srv-web` a été ajouté et le serial est passé à **2026121602**, puis la zone a été rechargée :

```bash
sudo named-checkzone groupe37.lab /etc/bind/zones/db.groupe37.lab
sudo rndc reload groupe37.lab
```

![Figure 37 – Nouveau serial 2026121602 validé sur ns1](images/figure-37.png)

*Figure 37 – Nouveau serial 2026121602 validé sur ns1*

Sur ns2, le nouveau serial et le nouvel alias sont déjà présents : la modification s'est propagée.

```bash
dig @192.168.37.11 groupe37.lab SOA +short
dig @192.168.37.11 www.groupe37.lab +short
```

![Figure 38 – ns2 à jour : serial 2026121602 et www](images/figure-38.png)

*Figure 38 – ns2 à jour : serial 2026121602 et www*

### AXFR depuis le client

```bash
dig @192.168.37.10 groupe37.lab AXFR
```

Résultat : **`Transfer failed.`** client1 (`192.168.37.100`) n'est pas dans `allow-transfer`. Le refus apparaît aussi dans le journal de ns1 à 17:33:25 (figure 52).

![Figure 39 – AXFR refusé depuis client1](images/figure-39.png)

*Figure 39 – AXFR refusé depuis client1*

### Panne de ns1

Le service de ns1 a été arrêté (`sudo systemctl stop named`), puis client1 a relancé `ping -c 2 srv-web`. La commande d'arrêt n'apparaît pas sur la capture, qui montre seulement le résultat côté client : le nom est toujours résolu, cette fois par le secondaire `192.168.37.11`, que client1 connaît comme deuxième DNS. ns1 a ensuite été relancé (`sudo systemctl start named`).

![Figure 40 – Résolution de srv-web pendant l'arrêt de ns1](images/figure-40.png)

*Figure 40 – Résolution de srv-web pendant l'arrêt de ns1*

---

## Étape 6 – Sécurisation

### 6.1 Clé TSIG pour les transferts

Une clé secrète partagée signe chaque transfert : une machine qui usurperait l'adresse de ns2 ne pourrait plus copier la zone.

Sur ns1 :

```bash
sudo tsig-keygen -a hmac-sha256 transfert-ns1-ns2 | sudo tee /etc/bind/transfert.key
sudo chown root:bind /etc/bind/transfert.key
sudo chmod 640 /etc/bind/transfert.key
```

Le même fichier a été recopié sur ns2, avec les mêmes droits. Le secret n'apparaît pas dans ce rapport.

`named.conf.local` de ns1 (extrait) :

```
include "/etc/bind/transfert.key";

server 192.168.37.11 {
    keys { transfert-ns1-ns2; };
};

zone "groupe37.lab" {
    type primary;
    file "/etc/bind/zones/db.groupe37.lab";
    allow-transfer { key transfert-ns1-ns2; };
    also-notify { 192.168.37.11; };
    notify yes;
};
```

Sur ns2, `include "/etc/bind/transfert.key";` et un bloc `server 192.168.37.10 { keys { transfert-ns1-ns2; }; };` ont été ajoutés au-dessus des zones secondaires. Après redémarrage, un transfert forcé :

```bash
sudo rndc retransfer groupe37.lab
sudo journalctl -u named -n 20 --no-pager | grep -i -E "transfer|tsig"
```

Le journal montre **`connected using 192.168.37.10#53 TSIG transfert-ns1-ns2`** puis **`transferred serial 2026121602: TSIG 'transfert-ns1-ns2'`** : 13 enregistrements, le nouvel alias `www` compris.

![Figure 41 – Transfert signé par TSIG](images/figure-41.png)

*Figure 41 – Transfert signé par TSIG*

**Contre-épreuve :** sans la clé, l'AXFR échoue, même lancé depuis la VM de ns2.

```bash
dig @192.168.37.10 groupe37.lab AXFR
```

![Figure 42 – AXFR sans clé : refusé](images/figure-42.png)

*Figure 42 – AXFR sans clé : refusé*

Avec la clé, la zone complète s'affiche, avec la signature TSIG en dernière ligne. L'option `-k fichier` de `dig` refusant de lire le fichier de clé, la clé a été passée avec l'option `-y` (voir « Difficultés »). La ligne de commande, qui contient le secret, a été retirée de la capture. On voit aussi que l'AXFR passe en **TCP**.

```bash
dig -y hmac-sha256:transfert-ns1-ns2:<secret> @192.168.37.10 groupe37.lab AXFR
```

![Figure 43 – AXFR avec la clé : zone complète (13 enregistrements, dont le MX), en TCP](images/figure-43.png)

*Figure 43 – AXFR avec la clé : zone complète (13 enregistrements, dont le MX), en TCP*

| Demande d'AXFR | Résultat |
|---|---|
| Depuis client1, sans clé | Refusée (figure 39) |
| Depuis la VM de ns2, sans clé | Refusée (figure 42) |
| Avec la clé TSIG | Acceptée (figure 43) |

### 6.2 Masquer la version de BIND

Avant, n'importe qui pouvait connaître la version exacte du serveur, ce qui aide un attaquant à cibler une faille :

```bash
dig @192.168.37.10 version.bind TXT CH +short
```

![Figure 44 – Version visible : 9.20.11-1ubuntu2.4-Ubuntu](images/figure-44.png)

*Figure 44 – Version visible : 9.20.11-1ubuntu2.4-Ubuntu*

Trois lignes ont été ajoutées dans le bloc `options` de ns1 et de ns2, puis la configuration a été rechargée avec `sudo rndc reconfig` :

```
    version "Non disponible";
    hostname none;
    server-id none;
```

![Figure 45 – Version masquée sur ns1](images/figure-45.png)

*Figure 45 – Version masquée sur ns1*

![Figure 46 – Version masquée sur ns2](images/figure-46.png)

*Figure 46 – Version masquée sur ns2*

### 6.3 Filtrer le port 53

Le DNS utilise **53/UDP** pour les requêtes ordinaires et **53/TCP** pour les grosses réponses et les transferts de zone (figure 43). Seul le LAN du TP doit y avoir accès.

**Sur ns1**, Oumy a ajouté les règles du TP (9993/udp, et 53/udp et 53/tcp depuis `192.168.37.0/24`), activé la journalisation et le pare-feu. La vérification a fait apparaître trois règles **plus anciennes**, venant d'un exercice précédent, qui ouvraient le port 53 à **tout le monde** (`53`, `53/udp` et `53/tcp` depuis `Anywhere`, en IPv4 et IPv6). Tant qu'elles existaient, les règles limitées au LAN ne servaient à rien. Elles ont été supprimées :

```bash
sudo ufw delete allow 53
sudo ufw delete allow 53/udp
sudo ufw delete allow 53/tcp
```

Chaque commande supprime la règle IPv4 et sa copie IPv6. Il ne reste pour le port 53 que les règles 3 et 4, limitées à `192.168.37.0/24`. Le port 22 (SSH) reste ouvert pour l'administration.

![Figure 47 – Pare-feu de ns1 après suppression des anciennes règles : port 53 ouvert au seul LAN](images/figure-47.png)

*Figure 47 – Pare-feu de ns1 après suppression des anciennes règles : port 53 ouvert au seul LAN*

**Sur ns2**, les deux règles de la partie 1 qui ouvraient le port 53 au réseau du Mac (`192.168.64.0/24`) ont été supprimées (`sudo ufw delete 5`, deux fois), et la journalisation a été activée (`sudo ufw logging on`). Il ne reste pour le port 53 que les règles `192.168.37.0/24` (7 et 8).

![Figure 48 – Pare-feu de ns2 : port 53 ouvert au seul LAN du TP](images/figure-48.png)

*Figure 48 – Pare-feu de ns2 : port 53 ouvert au seul LAN du TP*

**Tests.** Depuis client1, dans le LAN, ns2 répond toujours :

```bash
dig @192.168.37.11 srv-web.groupe37.lab +short
```

![Figure 49 – Le LAN est toujours servi](images/figure-49.png)

*Figure 49 – Le LAN est toujours servi*

Depuis le Mac de Karol, qui n'est **pas** dans le LAN du TP, une requête vers l'adresse de la VM sur le réseau UTM n'obtient aucune réponse :

```bash
dig @192.168.64.18 srv-web.groupe37.lab
```

![Figure 50 – Requête depuis le Mac : connection timed out](images/figure-50.png)

*Figure 50 – Requête depuis le Mac : connection timed out*

### 6.4 Analyse des journaux

**Pare-feu (ns2)**, juste après le test du Mac :

```bash
sudo journalctl -k --since "10 min ago" | grep "UFW BLOCK" | grep "DPT=53"
```

![Figure 51 – Paquets DNS du Mac bloqués par ufw](images/figure-51.png)

*Figure 51 – Paquets DNS du Mac bloqués par ufw*

| Champ | Valeur | Signification |
|---|---|---|
| `[UFW BLOCK]` | | Paquet rejeté par le pare-feu |
| `IN=enp0s1` | | Arrivé par la carte reliée au Mac |
| `SRC=192.168.64.1` | | Envoyé par le Mac, hors du LAN du TP |
| `DST=192.168.64.18` | | Adressé à la VM de Karol |
| `PROTO=UDP DPT=53` | | Une requête DNS |

Les trois lignes, à 5 secondes d'intervalle (18:07:55, 18:08:00, 18:08:05), correspondent aux trois tentatives de `dig` avant le `timed out`.

**BIND (ns1) :**

```bash
sudo journalctl -u named --since today --no-pager | grep -i -E "denied|refused"
```

![Figure 52 – Refus enregistrés par BIND sur ns1](images/figure-52.png)

*Figure 52 – Refus enregistrés par BIND sur ns1*

Ce journal retrace tout le TP. Les heures de la VM d'Oumy ont quelques minutes de retard sur celles de la VM de Karol, ce qui explique les petits écarts avec les autres captures :

| Heure | Ligne | Explication |
|---|---|---|
| 15:50:51 | `192.168.65.5 … query (cache) 'www.ucad.sn/A/IN' denied` | Le test de l'ACL (figure 14) |
| 16:00 à 16:59 | `notify to 192.168.37.11#53 failed: connection refused` | ns1 prévenait ns2 alors que BIND, sur la VM de Karol, n'écoutait pas encore sur 192.168.37.11 (avant l'étape 5) |
| 17:05 à 17:08 | `client 192.168.37.5 … zone transfer … denied` | Premiers essais de transfert de ns2 : il demandait les zones depuis l'adresse **.5** (dhcp) au lieu de **.11**. C'est la preuve de la cause du premier échec |
| 17:33:25 | `client 192.168.37.100 … AXFR … denied` | Le test AXFR depuis client1 (figure 39) |
| 17:49 à 17:52 | `client 192.168.37.5 … AXFR … denied` | Les AXFR lancés avec `dig` depuis la VM de Karol sans signature : celui de la figure 42 et les essais avec `-k`, où la clé n'avait pas pu être lue |

---

## Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| Binôme à distance, pas de réseau commun ; Tailscale ne transporte pas le DHCP | Tailscale est un VPN de niveau 3 : pas de broadcast | Réseau **ZeroTier** de niveau 2, partagé par les 3 VM |
| 5 machines demandées, 3 disponibles | Matériel limité (Mac M1 8 Go chez Karol) | Plusieurs adresses ZeroTier sur une même VM : un rôle = une adresse |
| Disque de la VM de Karol saturé (5,6 Mo libres) en cours de TP | L'agent `spice-vdagent` d'UTM (copier-coller Mac ↔ VM) écrivait la même erreur en boucle dans les journaux | Nettoyage (`journalctl --vacuum-size`, `apt clean`) et plafond permanent des journaux à 200 Mo (`SystemMaxUse=200M` dans `/etc/systemd/journald.conf.d/`) : 1,5 Go libres et stables |
| `join` refusé : `invalid network id` | L'identifiant de la machine (10 caractères) avait été utilisé à la place de celui du réseau (16 caractères) | `zerotier-cli join 633e31d8a265f7bd` |
| `websockify` : `No such file or directory: '/usr/share/novnc'` | Au TP VNC, noVNC avait été installé dans `/opt/noVNC` | noVNC tournait déjà (`Address already in use`) ; vérification avec `ss -tlnp` |
| Transfert de zone vers ns2 : `REFUSED` | La VM de ns2 a trois adresses (.5, .11, .20). BIND choisissait **.5** comme adresse de départ, que ns1 n'autorise pas (confirmé par le journal de ns1, figure 52) | `transfer-source 192.168.37.11;` et `notify-source 192.168.37.11;` dans les options de ns2 |
| `named-checkzone` : `multiple RRs of singleton type` après le changement de serial | L'en-tête (SOA et NS) avait été collé deux fois dans le fichier de zone. Tant que les deux SOA étaient identiques, BIND l'acceptait | Réécriture complète du fichier avec un seul en-tête |
| Options DNS de Kea non appliquées automatiquement sur client1 | Sur Ubuntu, `dhclient` ne transmet plus les options reçues à `systemd-resolved` | Serveurs et domaine appliqués avec `resolvectl dns` et `resolvectl domain` |
| `ping srv-web` : `Échec temporaire dans la résolution du nom`, alors que `resolvectl query srv-web` fonctionnait | Domaines de recherche ajoutés par Tailscale (`tail…ts.net`) et par le réseau NAT (`home`), placés avant `groupe37.lab`. Leur DNS renvoyait une erreur, et la résolution du nom court s'arrêtait là | `sudo tailscale down` et `sudo resolvectl domain enp0s1 ""` sur client1 pendant le TP : il ne reste que `search groupe37.lab` |
| `dig … -k /etc/bind/transfert.key` : `Couldn't read key … permission denied`, même avec `sudo` et une copie lisible | Lecture du fichier de clé bloquée pour `dig` sur cette version | Clé passée directement avec `dig -y hmac-sha256:nom:secret`, et ligne de commande retirée de la capture |
| `cat /etc/kea/kea-dhcp4.conf` : `Permission denied` | Le fichier de Kea est lisible par root seulement | `sudo cat` |
| Port 53 ouvert à tous sur ns1 malgré les règles du TP | Règles `ufw` d'un exercice précédent (`53`, `53/udp`, `53/tcp` depuis `Anywhere`) | Suppression avec `sudo ufw delete allow 53`, `… 53/udp`, `… 53/tcp` (figure 47) |

---

## Conclusion

Ce TP construit un service DNS complet : un serveur primaire qui fait autorité sur une zone directe et une zone inverse, un serveur secondaire qui se met à jour seul grâce au serial et au NOTIFY, et un serveur DHCP qui transmet aux clients les DNS et le domaine. Le test de panne montre l'intérêt du secondaire : quand ns1 s'arrête, les noms restent résolus.

La sécurisation montre qu'un DNS se protège à plusieurs niveaux : l'ACL limite qui peut interroger le serveur, TSIG limite qui peut copier la zone, la version masquée réduit les informations données à un attaquant, et le pare-feu filtre le port 53 avant même que BIND ne reçoive la requête. Les journaux de BIND et d'`ufw` permettent ensuite de vérifier chacune de ces protections.

Les contraintes du binôme ont aussi été formatrices. Travailler à distance a imposé un réseau de niveau 2 (ZeroTier), et regrouper plusieurs rôles sur une même VM a fait apparaître un vrai problème d'adresse source, réglé avec `transfer-source`. Enfin, plusieurs blocages ne venaient pas du DNS lui-même mais du poste client (domaines de recherche, `dhclient`) : un bon diagnostic consiste à tester chaque maillon séparément (`dig @serveur`, puis `resolvectl query`, puis `ping`).
