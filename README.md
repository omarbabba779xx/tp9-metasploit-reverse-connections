# TP 9 – Connexions inversées et analyse des payloads avec Metasploit

> **EMSI** · Encadrant : Pr. Akram CHHAYBI · Auteur : Omar BABBA · 20 décembre 2026
> Laboratoire **isolé Host-Only** · approche **défensive** · aucune charge malveillante exécutée

## En bref

Ce dépôt documente la réalisation du TP : étude du fonctionnement d'une connexion inversée (Reverse TCP), des options de **MSFvenom** et du module **handler** de Metasploit, puis analyse d'un transfert HTTP dans **Wireshark** et des traces visibles côté **Windows**.
Les éléments clés sont **surlignés en jaune** sur chaque capture.

| | |
|---|---|
| **Rapport** | [`rapport/Rapport_TP9.pdf`](rapport/Rapport_TP9.pdf) (5 pages) |
| **Annexe** | [`rapport/Annexe_captures.pdf`](rapport/Annexe_captures.pdf) (28 captures) |
| **Captures annotées** | [`captures/annotees/`](captures/annotees) |
| **Captures originales** | [`captures/originales/`](captures/originales) |

## Environnement

```text
        Réseau Host-Only 192.168.56.0/24
  ┌───────────────────┐        ┌───────────────────────┐
  │ Kali Linux        │◄──────►│ Windows 10 (cible)    │
  │ 192.168.56.10     │        │ 192.168.56.20         │
  │ Apache · Metasploit│       │ Defender actif        │
  └───────────────────┘        └───────────────────────┘
```

- VirtualBox 7.2.8, deux machines virtuelles, aucun accès NAT ni pont.
- Metasploit Framework 6.5.7-dev, Apache 2.4.69, Wireshark 4.6.9.
- Un instantané `avant-TP9` existe pour chaque machine.

## Résultats

| Partie | Résultat |
|---|---|
| 1. Réseau | Ping dans les deux sens, 0 % de perte (après une règle de pare-feu ICMP limitée à Kali) |
| 2. MSFvenom | Options `-p -f -e -i -x -o`, `LHOST` requis, `LPORT` 4444 par défaut, encodeur `x86/shikata_ga_nai` (rang excellent) |
| 3. HTTP | `tp3.txt` servi par Apache, téléchargé depuis Windows ; journal : `GET /tp3.txt 200` avec l'agent `WindowsPowerShell` |
| 4. Metasploit | `help`, `version`, `info exploit/multi/handler` (lecture seule) |
| 6. Wireshark | 11 paquets : SYN, SYN-ACK, ACK, `GET`, `200 OK`, FIN ; filtre `tcp.port == 4444` : 0 paquet |
| 7. Windows | Defender actif (True / True) ; connexion SynSent vers 192.168.56.103:1514 attribuée à `wazuh-agent.exe` (légitime) |

## Ce qui n'a pas été fait, et pourquoi

- **Partie 5** (session de démonstration) et **PCAP Reverse TCP sur le port 4444** : fichiers de l'enseignant non fournis. Ils sont signalés comme manquants, pas inventés.
- **`backdoor.exe`, lancement du handler, session Meterpreter** : volontairement non exécutés, l'énoncé les interdit.
- Aucune protection Windows n'a été désactivée.

## Captures

### Partie 1 – Laboratoire et connectivité

| N° | Contenu | Capture |
|---|---|---|
| 01 | `ipconfig` sur Windows | [voir](captures/annotees/01_partie1_windows_ipconfig.png) |
| 03 | `ipconfig /all` : 192.168.56.20, DHCP désactivé | [voir](captures/annotees/03_partie1_windows_ipconfig_all.png) |
| 04 | Kali : `ip -br addr` et `ip route` (le ping échoue avant la règle de pare-feu) | [voir](captures/annotees/04_partie1_kali_ip_et_ping_echec.png) |
| 05 | Windows : `Test-Connection` vers Kali, 4/4 | [voir](captures/annotees/05_partie1_windows_ping_vers_kali_ok.png) |
| 06b | Règle de pare-feu ICMP étroite créée | [voir](captures/annotees/06b_partie1_windows_regle_pare-feu_creee.png) |
| 07 | Kali : `ping -c 4` vers Windows, 0 % de perte | [voir](captures/annotees/07_partie1_kali_ping_vers_windows_ok.png) |

### Partie 2 – MSFvenom (lecture seule)

| N° | Contenu | Capture |
|---|---|---|
| 08 | `msfvenom --version` | [voir](captures/annotees/08_partie2_msfvenom_version.png) |
| 09 | Encodeur `x86/shikata_ga_nai` | [voir](captures/annotees/09_partie2_encodeur_shikata_ga_nai.png) |
| 10 | `msfvenom --help` | [voir](captures/annotees/10_partie2_msfvenom_help.png) |
| 11 | `msfvenom --list payloads` | [voir](captures/annotees/11_partie2_liste_payloads.png) |
| 12 | `msfvenom --list formats` | [voir](captures/annotees/12_partie2_liste_formats.png) |
| 13 | Options de `windows/meterpreter/reverse_tcp` | [voir](captures/annotees/13_partie2_list_options_reverse_tcp.png) |

### Partie 3 – Apache et transfert HTTP

| N° | Contenu | Capture |
|---|---|---|
| 14 | Apache actif, `tp3.txt`, `curl -I` | [voir](captures/annotees/14_partie3_apache_actif_et_curl.png) |
| 15 | Windows : `Invoke-WebRequest` puis `Get-Content` | [voir](captures/annotees/15_partie3_windows_telechargement_http.png) |
| 16 | Journal d'accès Apache | [voir](captures/annotees/16_partie3_kali_access_log_apache.png) |

### Partie 4 – Metasploit Framework

| N° | Contenu | Capture |
|---|---|---|
| 27 | `msfconsole` : `version` | [voir](captures/annotees/27_partie4_msfconsole_version.png) |
| 28 | `info exploit/multi/handler` | [voir](captures/annotees/28_partie4_msfconsole_info_handler.png) |
| 29 | `help` | [voir](captures/annotees/29_partie4_msfconsole_help.png) |

### Partie 6 – Wireshark

| N° | Contenu | Capture |
|---|---|---|
| 17 | `tshark` : liste des 11 paquets | [voir](captures/annotees/17_partie6_tshark_liste_paquets.png) |
| 18 | Capture complète : SYN, SYN-ACK, ACK | [voir](captures/annotees/18_partie6_wireshark_capture_complete.png) |
| 19 | Filtre `http` | [voir](captures/annotees/19_partie6_wireshark_filtre_http.png) |
| 20 | Filtre `tcp.port == 80` | [voir](captures/annotees/20_partie6_wireshark_filtre_tcp_port_80.png) |
| 21 | Filtre `tcp.port == 4444` : vide | [voir](captures/annotees/21_partie6_wireshark_filtre_tcp_port_4444_vide.png) |
| 22 | Filtre `ip.addr == 192.168.56.20` | [voir](captures/annotees/22_partie6_wireshark_filtre_ip_addr_windows.png) |

### Partie 7 – Détection sur Windows

| N° | Contenu | Capture |
|---|---|---|
| 24 | `Get-NetTCPConnection` | [voir](captures/annotees/24_partie7_windows_get_nettcpconnection.png) |
| 25 | `Get-Process` | [voir](captures/annotees/25_partie7_windows_get_process.png) |
| 26 | `Get-MpComputerStatus` : Defender actif | [voir](captures/annotees/26_partie7_windows_defender_status.png) |
| 30 | Processus propriétaire de la connexion 1514 : `wazuh-agent.exe` | [voir](captures/annotees/30_partie7_windows_processus_connexion_1514_wazuh.png) |

## Reproduire les commandes principales

```bash
# Kali
ip -br addr && ip route && ping -c 4 192.168.56.20
msfvenom --list encoders | grep -i shikata
sudo systemctl start apache2
printf 'TP3 - test de transfert HTTP\n' | sudo tee /var/www/html/tp3.txt
curl -I http://192.168.56.10/tp3.txt
sudo tail -n 20 /var/log/apache2/access.log
```

```powershell
# Windows
Test-Connection 192.168.56.10 -Count 4
Invoke-WebRequest -Uri "http://192.168.56.10/tp3.txt" -OutFile "$env:TEMP\tp3.txt"
Get-NetTCPConnection | Sort-Object State,RemoteAddress
Get-MpComputerStatus | Select-Object AMServiceEnabled,RealTimeProtectionEnabled
```

## Structure du dépôt

```text
.
├── README.md
├── rapport/        rapport PDF, annexe PDF et sources HTML
└── captures/
    ├── originales/   captures brutes
    ├── annotees/     captures avec surlignage jaune
    └── pour_rapport/ extraits recadrés utilisés dans le rapport
```

## Avertissement

Usage strictement pédagogique, dans un laboratoire isolé que l'on possède. Ne reproduisez ces techniques que sur des systèmes dont vous avez l'autorisation écrite.
