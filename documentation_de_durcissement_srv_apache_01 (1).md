# 🛡️ Documentation Complète de Durcissement — `SRV-APACHE-01`

* **Système d'exploitation :** Debian 12 (Bookworm) — Noyau Linux `6.1.0` (Architecture minimaliste sans environnement graphique)
* **Environnement d'hébergement :** Machine Virtuelle VMware
* **Rôle du serveur :** Serveur Web Apache2 durci (HTTP/HTTPS) avec administration distante sécurisée (SSH)
* **Score initial (Lynis) :** `65 %` (Installation de base)
* **Score final atteint (Lynis) :** **`90 %`** (`Hardening index: 90` sur 267 tests, **`0 Warning`**)

---

## 📈 1. Chronologie de Progression du Score Lynis (de 65 % à 90 %)

L'élévation du niveau de sécurité a été menée de façon incrémentale afin de valider la stabilité de chaque couche technique avant de passer à la suivante :

| Phase | Score Lynis | Actions majeures réalisées | Objectif technique |
| :--- | :---: | :--- | :--- |
| **Phase 0 — Socle OS & Stockage** | **65 % → 72 %** | Installation minimale Debian 12 **sans interface graphique (GUI)**, partitionnement **LVM sur volume chiffré LUKS2**, séparation des points de montage (`/`, `/var`, `/tmp`, `/home`, `swap`), mot de passe **GRUB2** (`PBKDF2`). | Réduire radicalement la surface d'attaque logicielle et garantir la confidentialité des données au repos. |
| **Phase 1 — Réseau, Pare-feu & SSH** | **72 % → 79 %** | Mise en place du pare-feu **`nftables`** (`policy drop`), déplacement de **SSH sur le port `2222`**, restriction `AllowUsers`, interdiction de `root` par mot de passe, déploiement de **`fail2ban`**, verrouillage DNS (`chattr +i`). | Bloquer tout flux entrant non sollicité et neutraliser les attaques par force brute sur l'accès d'administration. |
| **Phase 2 — Noyau (`sysctl`), Comptes & Audit** | **79 % → 85 %** | Application d'un profil **`sysctl` strict** (mémoire, ASLR, BPF, pile IPv4/IPv6), liste noire `modprobe`, restriction des compilateurs (`700`), expiration des mots de passe à 90 jours (`chage`), isolation PAM (`/tmp`), persistance `journald` + `rsyslog` + **`auditd`**. | Protéger l'espace noyau contre l'élévation de privilèges et assurer une traçabilité complète et infalsifiable. |
| **Phase 3 — Apache2, Intégrité & Nettoyage** | **85 % → 88 %** | Durcissement d'**Apache2** (`mod_security2`, `mod_evasive`, `mod_ssl`, `mod_headers`), initialisation de la base d'intégrité **AIDE** (`SHA512`), purge des clients en clair (`telnet`, `nis`, `tftp`) et masquage de `exim4` / `rc-local`. | Protéger la couche applicative web contre les attaques L7 (OWASP/DoS) et détecter toute altération de fichiers système. |
| **Phase 4 — Sandboxing `systemd` & Noyau Final** | **88 % → 90 %** | Confinement strict des démons critiques (`apache2`, `ssh`, `fail2ban`, `rsyslog`, `cron`, `unattended-upgrades`) via `systemd-analyze security`, verrouillage des modules noyau à chaud (`kernel.modules_disabled=1`) et `fs.protected_fifos=2`. | Isoler chaque service dans son propre espace restreint pour contenir toute compromission potentielle. |

---

## 🏗️ 2. Architecture Système, Stockage et Amorçage

### 2.1 Suppression de l'interface graphique (Minimisation de l'OS)
* **Choix architectural :** Installation de Debian 12 en mode serveur pur (aucun serveur X11, Wayland, GNOME, KDE ou gestionnaire de bureau installé).
* **Bénéfices de sécurité :** Suppression de centaines de paquets et bibliothèques graphiques inutiles, élimination des vecteurs d'attaque locaux liés à l'affichage et réduction de l'empreinte mémoire et disque.

### 2.2 Partitionnement LVM sur Volume Chiffré LUKS2
L'intégralité du système d'exploitation (hors `/boot`) repose sur un volume physique chiffré en **LUKS2** (`/dev/sda5` → `/dev/mapper/sda5_crypt`) découpé en volumes logiques LVM distincts afin d'éviter qu'une saturation de logs ou de fichiers temporaires ne bloque le système :

```text
NAME                             FSTYPE       SIZE MOUNTPOINT TYPE
sda                                            20G            disk
├─sda1                           ext2         487M /boot      part
├─sda2                                          1K            part
└─sda5                           crypto_LUKS 19,5G            part
  └─sda5_crypt                   LVM2_member 19,5G            crypt
    ├─SRV--APACHE--01--vg-root   ext4           4G /          lvm
    ├─SRV--APACHE--01--vg-var    ext4         1,7G /var       lvm
    ├─SRV--APACHE--01--vg-swap_1 swap         976M [SWAP]     lvm
    ├─SRV--APACHE--01--vg-tmp    ext4         364M /tmp       lvm
    └─SRV--APACHE--01--vg-home   ext4        12,5G /home      lvm
```

### 2.3 Protection de `/boot` et du Chargeur GRUB2
* **Permissions système :**
  * `/boot` restreint en **`700`** (`root:root`) pour empêcher la lecture des noyaux et images `initrd` par des utilisateurs non privilégiés.
  * `/boot/grub/grub.cfg` restreint en **`600`** (`root:root`).
* **Mot de passe administrateur GRUB2 (`/etc/grub.d/40_custom`) :**
  * Configuration de `set superusers="root"` et d'un condensat chiffré `password_pbkdf2 root grub.pbkdf2.sha512...` compilé via `update-grub`.
  * Empêche toute modification interactive des arguments du noyau au démarrage (ex. contournement `init=/bin/bash`).

### 2.4 Liste Noire des Modules Noyau (`/etc/modprobe.d/hardening-blacklist.conf`)
Blocage explicite via redirection vers `/bin/true` (`install <module> /bin/true`) des pilotes non requis par un serveur web :
* **Systèmes de fichiers anciens ou exotiques :** `cramfs`, `freevxfs`, `jffs2`, `hfs`, `hfsplus`, `udf`
* **Protocoles réseau rares :** `dccp`, `sctp`, `rds`, `tipc`
* **Périphériques externes :** `usb-storage`, `firewire-core`

---

## 🧠 3. Durcissement du Noyau Linux (`sysctl`)

Tous les paramètres noyau sont centralisés dans **`/etc/sysctl.d/99-hardening.conf`** et chargés au démarrage :

### 3.1 Protection de la Mémoire, des Processus et du Noyau
* `kernel.kptr_restrict = 2` : Masque totalement les adresses mémoire du noyau dans `/proc/kallsyms` et les journaux, y compris pour `root`.
* `kernel.dmesg_restrict = 1` : Réserve la lecture des messages du noyau (`dmesg`) au superutilisateur.
* `kernel.randomize_va_space = 2` : Active l'ASLR complet (aléatoirisation de l'espace d'adressage mémoire).
* `vm.mmap_min_addr = 65536` : Interdit l'allocation mémoire dans les 64 premiers Ko pour bloquer les exploits *NULL pointer dereference*.
* `kernel.yama.ptrace_scope = 1` : Restreint l'attachement `ptrace` aux seuls processus enfants directs.
* `kernel.unprivileged_bpf_disabled = 1` & `net.core.bpf_jit_harden = 2` : Bloque eBPF pour les utilisateurs standard et durcit le compilateur JIT.
* `kernel.modules_disabled = 1` : Verrouille la table des modules noyau après le démarrage (interdit l'injection de rootkits noyau à chaud jusqu'au prochain redémarrage).
* `kernel.kexec_load_disabled = 1` : Interdit le basculement à chaud vers un autre noyau via `kexec`.
* `kernel.sysrq = 0`, `kernel.core_uses_pid = 1`, `fs.suid_dumpable = 0` : Désactive les combinaisons Magic SysRq et interdit les vidages mémoire (*coredumps*) des binaires SUID.
* `kernel.panic = 10` & `kernel.panic_on_oops = 1` : Redémarre automatiquement le serveur sous 10 secondes en cas de corruption critique du noyau.
* `dev.tty.ldisc_autoload = 0` : Empêche le chargement automatique de disciplines de ligne TTY non sollicitées.

### 3.2 Intégrité du Système de Fichiers
* `fs.protected_hardlinks = 1` & `fs.protected_symlinks = 1` : Bloque la création de liens durs ou symboliques vers des fichiers dont l'utilisateur n'est pas propriétaire.
* `fs.protected_fifos = 2` & `fs.protected_regular = 2` : Empêche l'écriture dans des tubes nommés ou fichiers réguliers appartenant à autrui dans les dossiers partagés (`sticky bit` comme `/tmp`).

### 3.3 Durcissement de la Pile Réseau IPv4 / IPv6
* `net.ipv4.conf.all.rp_filter = 1` & `default.rp_filter = 1` : Filtrage de chemin inverse strict (*Reverse Path Filtering*) contre l'usurpation d'IP (*IP spoofing*).
* `net.ipv4.tcp_syncookies = 1` & `net.ipv4.tcp_rfc1337 = 1` : Protection contre les attaques *SYN flood* et *TIME-WAIT assassination*.
* `accept_redirects = 0`, `secure_redirects = 0`, `send_redirects = 0`, `accept_source_route = 0` (sur `all` et `default`) : Bloque le détournement de routage par redirections ICMP ou routage source.
* `log_martians = 1`, `icmp_echo_ignore_broadcasts = 1`, `icmp_ignore_bogus_error_responses = 1` : Journalise les paquets aux adresses anormales et neutralise les attaques par diffusion ICMP.
* `net.ipv4.conf.all.arp_ignore = 1` & `arp_announce = 2` : Durcissement des réponses et annonces ARP.
* `net.ipv4.tcp_timestamps = 0`, `tcp_sack = 0`, `tcp_dsack = 0`, `tcp_fack = 0` : Masque l'uptime système et désactive les extensions d'acquittement sélectif TCP.
* `net.ipv6.conf.all.disable_ipv6 = 1`, `default.disable_ipv6 = 1`, `lo.disable_ipv6 = 1`, `accept_ra = 0` : Désactivation complète d'IPv6.

---

## 🌐 4. Réseau, Pare-feu `nftables` et Durcissement SSH

### 4.1 Pare-feu Filtrant `nftables` (`/etc/nftables.conf` — droits `600`)
* **Politique par défaut :** `drop` sur les chaînes `input` et `forward`, `accept` sur `output`.
* **Flux entrants autorisés uniquement :**
  * Boucle locale (`iifname "lo" accept`).
  * Connexions établies et associées (`ct state established,related accept`).
  * Paquets ICMP / ICMPv6 nécessaires au diagnostic réseau.
  * **TCP `2222`** (Administration SSH), **TCP `80`** (HTTP), **TCP `443`** (HTTPS).
* **Rejet et journalisation :** Suppression immédiate des paquets invalides (`ct state invalid drop`) et journalisation limitée à 5 paquets/seconde (`limit rate 5/second log prefix "nft-input-drop: "`).

### 4.2 Serveur OpenSSH (`/etc/ssh/sshd_config` — droits `600`)
* **Port d'écoute :** Déplacé sur le port **`2222`** (`Port 2222`).
* **Contrôle d'accès :**
  * `PermitRootLogin without-password` : Interdit la connexion directe de `root` par mot de passe.
  * `AllowUsers user` : Autorise exclusivement le compte `user` à ouvrir une session distante.
  * `MaxAuthTries 3` : Limite à 3 tentatives d'authentification par connexion.
* **Options durcies et validées par Lynis :** `X11Forwarding no`, `AllowTcpForwarding`, `PermitTunnel`, `GatewayPorts`, `PermitUserEnvironment`, `StrictModes`, `IgnoreRhosts`, `LogLevel`, `ClientAliveInterval`, `ClientAliveCountMax`.
* **Bannières légales (`/etc/issue` et `/etc/issue.net`) :** Avertissement explicite affiché avant toute tentative d'authentification locale ou distante.

### 4.3 Protection Anti-Intrusion (`fail2ban`) & DNS Immuable
* **`fail2ban` :** Jail `sshd` active, surveillant les échecs d'authentification et bloquant dynamiquement les adresses IP attaquantes directement dans `nftables`.
* **DNS verrouillé (`/etc/resolv.conf`) :**
  * Trois serveurs DNS configurés : passerelle locale VMware (`192.168.134.2`), Quad9 (`9.9.9.9`) et Cloudflare (`1.1.1.1`).
  * Verrouillage en écriture par attribut étendu (`chattr +i /etc/resolv.conf`) et déclaration dans `/etc/dhcp/dhclient.conf` (`prepend domain-name-servers 9.9.9.9;`) pour empêcher tout écrasement lors des renouvellements DHCP.

---

## 👤 5. Comptes Utilisateurs, Permissions et Nettoyage Système

* **Politique d'expiration des mots de passe (`chage`) :** Appliquée aux comptes `root` et `user` avec une durée maximale de **90 jours** (`-M 90`), un délai minimum de **1 jour** (`-m 1`) et un avertissement **7 jours** avant expiration (`-W 7`).
* **Isolation PAM des répertoires temporaires :** Installation et activation de **`libpam-tmpdir`** (chaque session dispose d'un espace isolé dans `/tmp/user/<UID>`).
* **Restriction d'accès aux compilateurs :** Permissions passées à **`700`** (`root:root`) sur `/usr/bin/as`, `/usr/bin/gcc*`, `/usr/bin/g++*` et `/usr/bin/cc` afin d'empêcher la compilation locale d'exploits par un compte compromis.
* **Purge et masquage des services inutiles :**
  * Désinstallation des clients réseau non chiffrés (`telnet`, `nis`, `rsh-client`, `tftp`).
  * Arrêt et masquage complet (`systemctl mask`) de **`exim4.service`** (fermeture du port SMTP `25`) et **`rc-local.service`**.

---

## 🔒 6. Serveur Web Apache2 et Confinement `systemd` (`[ PROTÉGÉ ]`)

### 6.1 Modules de Sécurité Apache2
* **`security2_module` (ModSecurity) :** Pare-feu applicatif web (WAF) filtrant les injections SQL, XSS et requêtes malveillantes.
* **`evasive20_module` (mod_evasive) :** Protection contre les attaques par déni de service applicatif (HTTP DoS / bruteforce).
* **`ssl_module` & `headers_module` :** Chiffrement TLS et gestion sécurisée des en-têtes HTTP.

### 6.2 Sandboxing `systemd` via Drop-ins (`/etc/systemd/system/<service>.service.d/hardening.conf`)
Tous les démons critiques exposés ou liés à la sécurité ont été confinés et validés au niveau **`[ PROTÉGÉ ]`** dans `systemd-analyze security` :

| Service | Niveau `systemd` | Directives de confinement appliquées |
| :--- | :---: | :--- |
| **`apache2.service`** | **`[ PROTÉGÉ ]`** (`2.6 OK`) | `RuntimeDirectory=apache2`, `ProtectSystem`, `PrivateTmp=true`, filtrage des capacités et appels système. |
| **`fail2ban.service`** | **`[ PROTÉGÉ ]`** | `ProtectSystem=strict` (`ReadWritePaths=/var/run/fail2ban /var/lib/fail2ban /var/log`), `ProtectHome=true`, `ProtectProc=invisible`, `ProcSubset=pid`, `NoNewPrivileges=true`, `MemoryDenyWriteExecute=true`, `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX AF_NETLINK`, `CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_DAC_READ_SEARCH`, `SystemCallFilter=@system-service`, `UMask=0027`. |
| **`rsyslog.service`** | **`[ PROTÉGÉ ]`** | `ProtectSystem=strict` (`ReadWritePaths=/var/log /var/spool/rsyslog /run`), `ProtectHome=true`, `ProtectProc=invisible`, `ProcSubset=pid`, `NoNewPrivileges=true`, `MemoryDenyWriteExecute=true`, `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`, `CapabilityBoundingSet=CAP_SYSLOG CAP_DAC_OVERRIDE CAP_CHOWN CAP_FOWNER`, `SystemCallFilter=@system-service`, `UMask=0027`. |
| **`ssh.service`** | **`[ PROTÉGÉ ]`** | `ProtectSystem=full`, `PrivateTmp=true`, `PrivateDevices=true`, `ProtectKernelTunables/Modules/Logs=true`, `ProtectControlGroups=true`, `ProtectClock=true`, `ProtectHostname=true`, `RestrictRealtime=true`, `RestrictSUIDSGID=true`, `RestrictNamespaces=true`, `LockPersonality=true`, `MemoryDenyWriteExecute=true`, `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`, `SystemCallFilter=@system-service`. |
| **`cron.service` & `unattended-upgrades.service`** | Durcis | `ProtectKernelTunables/Modules/Logs=true`, `ProtectControlGroups=true`, `ProtectClock=true`, `ProtectHostname=true`, `RestrictRealtime=true`, `LockPersonality=true`, `SystemCallArchitectures=native`. |

---

## 📊 7. Journalisation, Audit Noyau et Contrôle d'Intégrité

### 7.1 Journalisation Double et Persistante
* **`systemd-journald` :** Stockage persistant activé sur disque (`/var/log/journal`).
* **`rsyslog` & `logrotate` :** Écriture des journaux système dans `/var/log/` avec rotation et compression automatiques.

### 7.2 Surveillance Temps Réel `auditd` (`/etc/audit/rules.d/99-hardening.rules`)
Traçage en écriture et modification d'attributs (`-p wa`) des fichiers critiques :
```text
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/group -p wa -k identity
-w /etc/gshadow -p wa -k identity
-w /etc/ssh/sshd_config -p wa -k sshd_config
-w /etc/nftables.conf -p wa -k firewall_config
-w /boot/grub/grub.cfg -p wa -k grub_config
-w /var/log/audit/ -p wa -k audit_logs
```

### 7.3 Intégrité des Fichiers (AIDE) & Maintenance Sécurisée
* **AIDE :** Algorithme de hachage forcé en **`SHA512`** (`Checksums = sha512` dans `/etc/aide/aide.conf`) avec base cryptographique de référence générée dans `/var/lib/aide/aide.db`.
* **Outils d'administration installés :** `lynis`, `aide`, `auditd`, `apt-listbugs`, `apt-listchanges`, `needrestart`, `unattended-upgrades`.

---

## 🛠️ 8. Scripts d'Exploitation et Maintenance Courante

### 8.1 Scripts disponibles dans `/root/`
* **`/root/audit_complet.sh`** : Script de diagnostic en lecture seule vérifiant 10 points critiques (état des services systemd, ports en écoute, règles `nftables`, jails `fail2ban`, paramètres `sshd -T`, configuration et sandboxing Apache2, partitions LUKS2/GRUB, persistance des logs, base AIDE, permissions sensibles, clés `sysctl` et rapport Lynis).
* **`/root/finaliser_hardening.sh`** & **`/root/durcissement_plus.sh`** : Scripts d'automatisation idempotents du durcissement.

### 8.2 Commandes d'Exploitation Quotidienne
* **Connexion SSH distante :**
  ```bash
  ssh -p 2222 user@192.168.134.136
  ```
* **Lancer un contrôle de santé complet :**
  ```bash
  /root/audit_complet.sh
  ```
* **Vérifier l'intégrité des fichiers système avec AIDE :**
  ```bash
  aide --check
  ```
* **Mettre à jour la base AIDE après une modification légitime ou un `apt upgrade` :**
  ```bash
  aideinit -y -f && cp /var/lib/aide/aide.db.new /var/lib/aide/aide.db
  ```
* **Consulter les alertes `auditd` sur les fichiers sensibles :**
  ```bash
  ausearch -k identity -i
  ausearch -k sshd_config -i
  ```