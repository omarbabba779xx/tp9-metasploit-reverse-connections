<div align="center">

# TP 9 · Connexions inversées et analyse des payloads avec Metasploit

**Un laboratoire défensif et isolé : comprendre, observer et détecter une connexion inversée, sans jamais lancer d'attaque.**

![Metasploit](https://img.shields.io/badge/Metasploit-6.5.7--dev-FFE600?style=for-the-badge&labelColor=000000)
![Wireshark](https://img.shields.io/badge/Wireshark-4.6.9-FFE600?style=for-the-badge&labelColor=000000)
![Kali](https://img.shields.io/badge/Kali-Linux-FFE600?style=for-the-badge&labelColor=000000)
![Windows](https://img.shields.io/badge/Windows-10-FFE600?style=for-the-badge&labelColor=000000)
![Reseau](https://img.shields.io/badge/R%C3%A9seau-Host--Only-FFE600?style=for-the-badge&labelColor=000000)
![Usage](https://img.shields.io/badge/Usage-d%C3%A9fensif-FFE600?style=for-the-badge&labelColor=000000)

`EMSI` · Pr. Akram CHHAYBI · Omar BABBA · 20 décembre 2026

</div>

---

## Sommaire

- [Pourquoi ce dépôt](#pourquoi-ce-dépôt)
- [Le laboratoire](#le-laboratoire)
- [L'idée en une image](#lidée-en-une-image)
- [Le parcours en 28 étapes](#le-parcours-en-28-étapes)
- [Ce qu'on retient](#ce-quon-retient)
- [Limites assumées](#limites-assumées)
- [Structure du dépôt](#structure-du-dépôt)
- [Avertissement](#avertissement)

## Pourquoi ce dépôt

Une connexion inversée (*reverse TCP*) est l'une des techniques les plus répandues pour contrôler une machine à distance : c'est **la cible qui appelle l'attaquant**, ce qui contourne les pare-feu qui ne filtrent que le trafic entrant.
Pour la détecter, il faut d'abord savoir à quoi elle ressemble. Ce TP le fait **sans rien exécuter de malveillant** :

- on lit les options de MSFvenom et du module *handler* de Metasploit ;
- on observe un transfert HTTP réel, des journaux du serveur jusqu'au paquet dans Wireshark ;
- on apprend à relier une connexion réseau à son **processus** côté Windows.

Chaque capture ci-dessous est la preuve d'une commande réellement exécutée dans les machines virtuelles. Les éléments importants sont **surlignés en jaune**.

## Le laboratoire

| Machine | Adresse | Rôle |
|---|---|---|
| **Kali Linux** | `192.168.56.10/24` | Apache, Metasploit, Wireshark |
| **Windows 10** | `192.168.56.20/24` | Poste cible, Defender actif |

- VirtualBox 7.2.8 · réseau **Host-Only** `192.168.56.0/24` · aucun NAT, aucun pont : rien ne sort du laboratoire.
- Un instantané `avant-TP9` existe pour chaque machine.
- Aucune protection de Windows n'a été désactivée.

## L'idée en une image

```mermaid
flowchart LR
    subgraph REV["Reverse TCP (étudié)"]
        direction LR
        C1["Cible Windows"] -- "1. la cible appelle<br/>(SYN vers le port 4444)" --> K1["Kali : handler à l'écoute"]
    end
    subgraph WEB["Transfert HTTP (réalisé)"]
        direction LR
        C2["Windows 192.168.56.20"] -- "SYN, GET /tp3.txt" --> K2["Kali : Apache, port 80"]
        K2 -- "SYN-ACK, 200 OK" --> C2
    end
    style C1 fill:#FFE600,stroke:#000,color:#000
    style K1 fill:#000,stroke:#000,color:#FFE600
    style C2 fill:#FFE600,stroke:#000,color:#000
    style K2 fill:#000,stroke:#000,color:#FFE600
```

Dans les deux cas c'est **le client qui ouvre la connexion**. Dans le transfert HTTP du labo il va vers un serveur web ; dans une connexion inversée il va vers l'attaquant, ce qui se reconnaît à un SYN **sortant** vers un port atypique comme `4444`.

## Le parcours en 28 étapes

Les étapes suivent **l'ordre réel de réalisation**. Chaque étape indique la partie du TP concernée, la commande, ce qu'elle cherche à montrer et le résultat obtenu.

<details>
<summary><b>Index des étapes</b></summary>

1. [Adresse IP de la cible Windows](#étape-1--adresse-ip-de-la-cible-windows)
2. [Détail de la configuration Windows](#étape-2--détail-de-la-configuration-windows)
3. [Adressage de Kali et premier test de ping](#étape-3--adressage-de-kali-et-premier-test-de-ping)
4. [Preuve que le lien fonctionne dans l'autre sens](#étape-4--preuve-que-le-lien-fonctionne-dans-lautre-sens)
5. [Règle de pare-feu minimale](#étape-5--règle-de-pare-feu-minimale)
6. [Connectivité validée](#étape-6--connectivité-validée)
7. [Version de MSFvenom](#étape-7--version-de-msfvenom)
8. [Étude de l'encodeur Shikata Ga Nai](#étape-8--étude-de-lencodeur-shikata-ga-nai)
9. [Aide de MSFvenom](#étape-9--aide-de-msfvenom)
10. [Catalogue des payloads](#étape-10--catalogue-des-payloads)
11. [Formats de sortie](#étape-11--formats-de-sortie)
12. [Options du payload Reverse TCP](#étape-12--options-du-payload-reverse-tcp)
13. [Serveur HTTP de test sur Kali](#étape-13--serveur-http-de-test-sur-kali)
14. [Téléchargement depuis Windows](#étape-14--téléchargement-depuis-windows)
15. [Ce que le serveur a enregistré](#étape-15--ce-que-le-serveur-a-enregistré)
16. [Le trafic en ligne de commande](#étape-16--le-trafic-en-ligne-de-commande)
17. [Capture complète dans Wireshark](#étape-17--capture-complète-dans-wireshark)
18. [Filtre `http`](#étape-18--filtre-http)
19. [Filtre `tcp.port == 80`](#étape-19--filtre-tcp.port-==-80)
20. [Filtre `tcp.port == 4444`](#étape-20--filtre-tcp.port-==-4444)
21. [Filtre `ip.addr == 192.168.56.20`](#étape-21--filtre-ip.addr-==-192.168.56.20)
22. [Connexions réseau de Windows](#étape-22--connexions-réseau-de-windows)
23. [Processus en cours](#étape-23--processus-en-cours)
24. [État de l'antivirus](#étape-24--état-de-lantivirus)
25. [Console Metasploit](#étape-25--console-metasploit)
26. [Fiche du module handler](#étape-26--fiche-du-module-handler)
27. [Aide de la console](#étape-27--aide-de-la-console)
28. [Identifier le propriétaire de la connexion suspecte](#étape-28--identifier-le-propriétaire-de-la-connexion-suspecte)

</details>

### Étape 1 · Adresse IP de la cible Windows

`Partie 1`

```text
ipconfig
```

Première vérification : la VM Windows est-elle bien sur le réseau Host-Only du laboratoire ?

**Résultat.** IPv4 **192.168.56.20**, masque 255.255.255.0, passerelle 192.168.56.1.

<p align="center"><img src="captures/annotees/01_partie1_windows_ipconfig.png" alt="Étape 1 : Adresse IP de la cible Windows" width="860"></p>

### Étape 2 · Détail de la configuration Windows

`Partie 1`

```text
ipconfig /all
```

Version détaillée, pour documenter la carte réseau et vérifier que l'adresse est statique.

**Résultat.** Hôte `DESKTOP-LIJD7CI`, carte Intel PRO/1000 MT, MAC `08-00-27-37-D1-DD`, **DHCP désactivé** : l'adresse est fixe.

<p align="center"><img src="captures/annotees/03_partie1_windows_ipconfig_all.png" alt="Étape 2 : Détail de la configuration Windows" width="860"></p>

### Étape 3 · Adressage de Kali et premier test de ping

`Partie 1`

```text
sudo ip addr flush dev eth0 · sudo ip addr add 192.168.56.10/24 dev eth0 · ip -br addr · ip route · ping -c 4 192.168.56.20
```

Kali était sur un autre sous-réseau (172.28.128.0/24) : son adresse est fixée à la main dans le réseau du labo (réglage **temporaire**, perdu au redémarrage). Puis un ping vers Windows.

**Résultat.** `eth0` passe en **192.168.56.10/24** et la route `192.168.56.0/24` apparaît. En revanche le ping donne **100 % de perte** : le pare-feu Windows bloque par défaut l'écho ICMP entrant.

<p align="center"><img src="captures/annotees/04_partie1_kali_ip_et_ping_echec.png" alt="Étape 3 : Adressage de Kali et premier test de ping" width="860"></p>

### Étape 4 · Preuve que le lien fonctionne dans l'autre sens

`Partie 1`

```text
Test-Connection 192.168.56.10 -Count 4
```

Le test inverse, depuis Windows vers Kali, permet de localiser le problème : le réseau est bon, seul le sens Kali vers Windows est filtré.

**Résultat.** **4 réponses sur 4** : la couche réseau est saine, c'est bien une règle de pare-feu qui bloque.

<p align="center"><img src="captures/annotees/05_partie1_windows_ping_vers_kali_ok.png" alt="Étape 4 : Preuve que le lien fonctionne dans l'autre sens" width="860"></p>

### Étape 5 · Règle de pare-feu minimale

`Partie 1`

```text
New-NetFirewallRule -DisplayName 'TP9 ICMPv4 echo depuis Kali' -Direction Inbound -Protocol ICMPv4 -IcmpType 8 -RemoteAddress 192.168.56.10 -Action Allow -Profile Any
```

Au lieu de désactiver le pare-feu, une seule règle étroite est ajoutée : ICMP type 8 (écho), **uniquement depuis Kali**.

**Résultat.** Règle `Enabled : True`, `Direction : Inbound`, `Action : Allow`. Aucune protection n'est désactivée. *La règle a été supprimée à la fin du TP.*

<p align="center"><img src="captures/annotees/06b_partie1_windows_regle_pare-feu_creee.png" alt="Étape 5 : Règle de pare-feu minimale" width="860"></p>

### Étape 6 · Connectivité validée

`Partie 1`

```text
ping -c 4 192.168.56.20
```

Même test qu'à l'étape 3, après la règle.

**Résultat.** **4 paquets reçus, 0 % de perte**, RTT moyen 0,473 ms, `ttl=128` (valeur typique d'un système Windows).

<p align="center"><img src="captures/annotees/07_partie1_kali_ping_vers_windows_ok.png" alt="Étape 6 : Connectivité validée" width="860"></p>

### Étape 7 · Version de MSFvenom

`Partie 2`

```text
msfvenom --version
```

Premier contact avec l'outil de génération de payloads, en lecture seule.

**Résultat.** La sortie est `msfvenom: version unknown`, reportée telle quelle.

<p align="center"><img src="captures/annotees/08_partie2_msfvenom_version.png" alt="Étape 7 : Version de MSFvenom" width="860"></p>

### Étape 8 · Étude de l'encodeur Shikata Ga Nai

`Partie 2`

```text
msfvenom --list encoders | grep -i shikata
```

Recherche de l'encodeur polymorphe le plus connu de Metasploit.

**Résultat.** `x86/shikata_ga_nai`, rang **excellent**, « Polymorphic XOR Additive Feedback Encoder ». Il est **décrit, jamais utilisé** pour générer un fichier.

<p align="center"><img src="captures/annotees/09_partie2_encodeur_shikata_ga_nai.png" alt="Étape 8 : Étude de l'encodeur Shikata Ga Nai" width="860"></p>

### Étape 9 · Aide de MSFvenom

`Partie 2`

```text
msfvenom --help | head -40
```

Repérer les paramètres qui comptent pour un payload.

**Résultat.** Surlignés : `-p` (payload), `-f` (format), `-e` (encodeur), `-o` (fichier de sortie), `-i` (itérations) et `-x` (modèle d'exécutable).

<p align="center"><img src="captures/annotees/10_partie2_msfvenom_help.png" alt="Étape 9 : Aide de MSFvenom" width="860"></p>

### Étape 10 · Catalogue des payloads

`Partie 2`

```text
msfvenom --list payloads | head -30
```

Mesurer l'étendue du catalogue et repérer les familles `reverse_tcp`.

**Résultat.** **2 616 payloads** au total, dont de nombreuses variantes `meterpreter/reverse_tcp` par plateforme.

<p align="center"><img src="captures/annotees/11_partie2_liste_payloads.png" alt="Étape 10 : Catalogue des payloads" width="860"></p>

### Étape 11 · Formats de sortie

`Partie 2`

```text
msfvenom --list formats
```

Voir sous quelles formes un payload peut être exporté (exécutable, script, tableau d'octets…).

**Résultat.** Deux familles : formats **exécutables** et formats de **transformation** (`base64`, `hex`, `powershell`, `python`, `raw`…). Aucune génération n'est lancée.

<p align="center"><img src="captures/annotees/12_partie2_liste_formats.png" alt="Étape 11 : Formats de sortie" width="860"></p>

### Étape 12 · Options du payload Reverse TCP

`Partie 2`

```text
msfvenom -p windows/meterpreter/reverse_tcp --list-options | head -22
```

Lire les paramètres du payload étudié sans le produire.

**Résultat.** Windows, x86, Rank Normal, 297 octets. Options : **`LHOST` requis** (adresse où la cible se connecte), **`LPORT` 4444** par défaut, `EXITFUNC process`.

<p align="center"><img src="captures/annotees/13_partie2_list_options_reverse_tcp.png" alt="Étape 12 : Options du payload Reverse TCP" width="860"></p>

### Étape 13 · Serveur HTTP de test sur Kali

`Partie 3`

```text
sudo systemctl start apache2 · printf 'TP3 - test de transfert HTTP\n' | sudo tee /var/www/html/tp3.txt · curl -I http://192.168.56.10/tp3.txt
```

Un transfert légitime et inoffensif sert de base à l'analyse réseau : un simple fichier texte de 29 octets.

**Résultat.** Apache `active (running)` (il est désactivé au démarrage, donc lancé à la main). `curl -I` renvoie **`HTTP/1.1 200 OK`**, `Content-Length: 29`.

<p align="center"><img src="captures/annotees/14_partie3_apache_actif_et_curl.png" alt="Étape 13 : Serveur HTTP de test sur Kali" width="860"></p>

### Étape 14 · Téléchargement depuis Windows

`Partie 3`

```text
Invoke-WebRequest -Uri "http://192.168.56.10/tp3.txt" -OutFile "$env:TEMP\tp3.txt" · Get-Content "$env:TEMP\tp3.txt"
```

La cible télécharge le fichier comme le ferait un script.

**Résultat.** Le contenu lu est **identique** à celui du serveur : `TP3 - test de transfert HTTP`.

<p align="center"><img src="captures/annotees/15_partie3_windows_telechargement_http.png" alt="Étape 14 : Téléchargement depuis Windows" width="860"></p>

### Étape 15 · Ce que le serveur a enregistré

`Partie 3`

```text
sudo tail -n 20 /var/log/apache2/access.log
```

Regarder la même scène côté serveur.

**Résultat.** `GET /tp3.txt` code **200** depuis **192.168.56.20**, avec l'agent `WindowsPowerShell/5.1…` : un client scripté se distingue d'un navigateur. La ligne `HEAD` vient du `curl` de Kali. Deux `GET` apparaissent : un premier essai, puis le téléchargement capturé.

<p align="center"><img src="captures/annotees/16_partie3_kali_access_log_apache.png" alt="Étape 15 : Ce que le serveur a enregistré" width="860"></p>

### Étape 16 · Le trafic en ligne de commande

`Partie 6`

```text
tshark -r /tmp/tp3_http.pcap | head -20
```

La capture `tcpdump` faite pendant le téléchargement est relue avant de l'ouvrir dans l'interface graphique.

**Résultat.** **11 paquets** : handshake TCP, `GET`, `200 OK`, fermeture.

<p align="center"><img src="captures/annotees/17_partie6_tshark_liste_paquets.png" alt="Étape 16 : Le trafic en ligne de commande" width="860"></p>

### Étape 17 · Capture complète dans Wireshark

`Partie 6`

```text
wireshark /tmp/tp3_http.pcap
```

Le cœur de l'analyse : lire la conversation paquet par paquet.

**Résultat.** Paquets 3-4-5 : **SYN → SYN-ACK → ACK**, c'est la poignée de main à trois temps, ouverte par Windows. Puis `GET /tp3.txt` (6) et `200 OK` (8). Les paquets 1-2 sont la fin d'une connexion antérieure.

<p align="center"><img src="captures/annotees/18_partie6_wireshark_capture_complete.png" alt="Étape 17 : Capture complète dans Wireshark" width="860"></p>

### Étape 18 · Filtre `http`

`Partie 6`

```text
http
```

Isoler la couche applicative.

**Résultat.** **2 paquets sur 11** : la requête et la réponse, en clair et lisibles.

<p align="center"><img src="captures/annotees/19_partie6_wireshark_filtre_http.png" alt="Étape 18 : Filtre `http`" width="860"></p>

### Étape 19 · Filtre `tcp.port == 80`

`Partie 6`

```text
tcp.port == 80
```

Isoler tout le flux du serveur web.

**Résultat.** Les 11 paquets : tout l'échange passe par le port 80.

<p align="center"><img src="captures/annotees/20_partie6_wireshark_filtre_tcp_port_80.png" alt="Étape 19 : Filtre `tcp.port == 80`" width="860"></p>

### Étape 20 · Filtre `tcp.port == 4444`

`Partie 6`

```text
tcp.port == 4444
```

Chercher la signature d'une connexion inversée Metasploit (port d'écoute par défaut).

**Résultat.** **0 paquet affiché** : il n'y a aucune connexion inversée dans ce labo. Le PCAP de démonstration de l'enseignant, qui en contient une, n'a pas été fourni.

<p align="center"><img src="captures/annotees/21_partie6_wireshark_filtre_tcp_port_4444_vide.png" alt="Étape 20 : Filtre `tcp.port == 4444`" width="860"></p>

### Étape 21 · Filtre `ip.addr == 192.168.56.20`

`Partie 6`

```text
ip.addr == 192.168.56.20
```

Isoler tout ce que fait la cible Windows.

**Résultat.** Les 11 paquets (100 %) : la capture ne contient que l'échange entre les deux machines du labo.

<p align="center"><img src="captures/annotees/22_partie6_wireshark_filtre_ip_addr_windows.png" alt="Étape 21 : Filtre `ip.addr == 192.168.56.20`" width="860"></p>

### Étape 22 · Connexions réseau de Windows

`Partie 7`

```text
Get-NetTCPConnection | Sort-Object State,RemoteAddress
```

Passage côté défenseur : que fait la machine sur le réseau ?

**Résultat.** Beaucoup de ports en écoute (135, 445, 139, 5040…), normaux pour Windows, et **une connexion `SynSent`** vers `192.168.56.103:1514` à examiner.

<p align="center"><img src="captures/annotees/24_partie7_windows_get_nettcpconnection.png" alt="Étape 22 : Connexions réseau de Windows" width="860"></p>

### Étape 23 · Processus en cours

`Partie 7`

```text
Get-Process | Select-Object -First 15 Name,Id,Path
```

Savoir à quoi ressemblent des processus sains avant de chercher des anomalies.

**Résultat.** Chemins attendus : `System32`, `Explorer`. Rien d'inhabituel dans les 15 premiers.

<p align="center"><img src="captures/annotees/25_partie7_windows_get_process.png" alt="Étape 23 : Processus en cours" width="860"></p>

### Étape 24 · État de l'antivirus

`Partie 7`

```text
Get-MpComputerStatus | Select-Object AMServiceEnabled,RealTimeProtectionEnabled
```

Vérifier que les protections sont en place pendant tout le TP.

**Résultat.** **`AMServiceEnabled True`** et **`RealTimeProtectionEnabled True`** : Defender est actif.

<p align="center"><img src="captures/annotees/26_partie7_windows_defender_status.png" alt="Étape 24 : État de l'antivirus" width="860"></p>

### Étape 25 · Console Metasploit

`Partie 4`

```text
msfconsole · version
```

Ouvrir le framework, sans lancer le moindre module.

**Résultat.** **Metasploit 6.5.7-dev** : 2 711 exploits, 1 366 auxiliary, 2 616 payloads, 437 post, 57 encoders. La bannière « kernel panic » est une plaisanterie de l'interface.

<p align="center"><img src="captures/annotees/27_partie4_msfconsole_version.png" alt="Étape 25 : Console Metasploit" width="860"></p>

### Étape 26 · Fiche du module handler

`Partie 4`

```text
info exploit/multi/handler
```

Comprendre l'outil qui **reçoit** les connexions inversées.

**Résultat.** « Generic Payload Handler » : un *stub* sans exploit, qui reçoit les payloads lancés hors du framework. Il n'est **pas démarré**, car l'énoncé l'interdit.

<p align="center"><img src="captures/annotees/28_partie4_msfconsole_info_handler.png" alt="Étape 26 : Fiche du module handler" width="860"></p>

### Étape 27 · Aide de la console

`Partie 4`

```text
help
```

Cartographier les commandes disponibles.

**Résultat.** Lecture seule : aucune commande `use`, `set` ni `exploit` n'a été exécutée.

<p align="center"><img src="captures/annotees/29_partie4_msfconsole_help.png" alt="Étape 27 : Aide de la console" width="860"></p>

### Étape 28 · Identifier le propriétaire de la connexion suspecte

`Partie 7`

```text
Get-Process -Id (Get-NetTCPConnection -RemotePort 1514).OwningProcess | Select-Object Name,Id,Path
```

Relier la connexion de l'étape 22 à un processus, puis vérifier son chemin.

**Résultat.** **`wazuh-agent.exe`**, dans `C:\Program Files (x86)\ossec-agent` : un agent de supervision **légitime**, dont le serveur ne répond pas (d'où `SynSent`). Une connexion inhabituelle n'est pas une preuve de compromission.

<p align="center"><img src="captures/annotees/30_partie7_windows_processus_connexion_1514_wazuh.png" alt="Étape 28 : Identifier le propriétaire de la connexion suspecte" width="860"></p>

## Ce qu'on retient

| Notion | Ce que le labo a montré |
|---|---|
| **Handshake TCP** | SYN, SYN-ACK, ACK, toujours ouvert par le client (étape 18). |
| **LHOST / LPORT** | Le payload sait où appeler (`LHOST`, requis) et sur quel port (`LPORT`, 4444 par défaut) ; le handler doit écouter exactement au même endroit (étapes 13 et 28). |
| **Encodage ≠ protection** | Shikata Ga Nai modifie le contenu à chaque génération mais son décodeur reste repérable ; la détection moderne se fonde sur le **comportement** (étape 9). |
| **Traces serveur** | Un agent `WindowsPowerShell` dans `access.log` trahit un téléchargement scripté (étape 16). |
| **Connexion suspecte ≠ malveillante** | `192.168.56.103:1514` était l'agent Wazuh : toujours relier une connexion à son processus, son chemin et sa signature (étapes 22 et 28). |

**Trois indicateurs de compromission à surveiller :** une connexion sortante vers un port atypique depuis un processus inattendu · un exécutable lancé depuis `Temp` ou `AppData` sans signature · un téléchargement scripté suivi d'une exécution.

**Trois protections qui comptent :** un antivirus ou EDR actif en temps réel (étape 26) · le filtrage du trafic **sortant** et la segmentation · la journalisation et la supervision (Sysmon, Wazuh, IDS).

## Limites assumées

- **Non fourni :** la session de démonstration (partie 5) et le PCAP de connexion inversée sur le port 4444 sont des documents de l'enseignant. Ils ne sont pas simulés : l'étape 21 montre honnêtement un filtre vide.
- **Volontairement non exécuté :** génération de `backdoor.exe`, démarrage du handler, session Meterpreter. L'énoncé les interdit.
- Deux réglages du labo sont documentés : l'adresse IP de Kali est temporaire, et la règle de pare-feu de l'étape 5 a été **supprimée** après le TP.

## Structure du dépôt

```text
.
├── README.md
├── captures/
│   ├── annotees/       captures avec surlignage jaune (celles de ce README)
│   ├── originales/     captures brutes
│   └── pour_rapport/   extraits recadrés
└── rapport/            documents rendus (PDF et sources HTML)
```

## Avertissement

Travail pédagogique réalisé dans un laboratoire isolé que l'auteur possède. Ne reproduisez ces techniques que sur des systèmes pour lesquels vous avez une **autorisation écrite**.
