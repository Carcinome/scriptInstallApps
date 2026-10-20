# Procédure d'installation — poste OL9.6 custom

Cette page décrit le cycle complet : construire le bundle, le transférer, l'installer, le vérifier, et traiter un poste déjà déployé. Le détail de chaque fonction est dans [DOCUMENTATION.md](DOCUMENTATION.md), la vue d'ensemble dans [README.md](README.md).

## 0. Prérequis

- Une machine Oracle Linux 9.6 **cible**, installée depuis `OracleLinux-R9-U6-x86_64-dvd.iso`, sans accès internet nécessaire.
- Une VM Oracle Linux 9.6 **de fabrication** (VM A), installée depuis le **même ISO**, **avec accès internet** (pour EPEL).
  Ne jamais lancer `dnf update` dessus : elle doit rester alignée sur la base de la cible. Prendre un snapshot dès qu'elle est prête, elle resservira à chaque nouveau bundle.
- Le tarball JDK Temurin (ex. `8.0.392-tem`) et les `.desktop`. On peut les reprendre d'un bundle précédent (voir 1c).

Vérifier que la VM A est saine (lecture seule, rien n'est modifié) :

```bash
cat /etc/oracle-release
rpm -q oraclelinux-release
sudo dnf history list
```

Attendu : `Oracle Linux Server release 9.6`, `oraclelinux-release-9.6-...`, et **une seule ligne** `Install` dans l'historique. Une ligne `Upgrade` ou `Downgrade` veut dire que la VM a dérivé : la refaire depuis l'ISO.

## 1. Construire le bundle sur la VM de fabrication

Le bundle contient **deux lots de RPM séparés**, chacun avec son propre `SHA256SUMS`, plus le JDK et les raccourcis :

- `libreoffice/` : LibreOffice et tout son jeu de dépendances (`--alldeps`), pris **depuis l'ISO**.
- `rpms/` : le reste (wireshark, jq, xterm, inotify-tools, gettext, java headless), aussi en `--alldeps`, pris depuis l'ISO sauf `inotify-tools`, qui vient du dépôt EPEL.

Pourquoi l'ISO plutôt que les dépôts en ligne : ils avancent en continu (9.7, 9.8...) alors que la cible est en 9.6. Avec `--alldeps`, ils ramèneraient des versions plus récentes que l'OS de base et `dnf` refuserait de les installer (« cannot install both »). L'ISO contient exactement les versions 9.6, donc `--alldeps` y est sans risque.

### 1.0 Déclarer l'ISO comme dépôt (une fois par VM)

Rendre l'ISO lisible :

```bash
sudo mkdir -p /mnt/iso
lsblk
```

- Si `lsblk` montre `sr0` de type `rom` (environ 12,7 G), l'ISO est branchée comme lecteur CD : `sudo mount -o ro /dev/sr0 /mnt/iso`.
- Sinon, depuis un fichier ISO : `sudo mount -o loop,ro /chemin/vers/OracleLinux-R9-U6-x86_64-dvd.iso /mnt/iso`.

Vérifier : `ls /mnt/iso` doit montrer `AppStream` et `BaseOS`. Ce montage **disparaît au redémarrage**.

Créer `/etc/yum.repos.d/iso.repo` avec ce contenu :

```ini
[iso-baseos]
name=OL9.6 ISO BaseOS
baseurl=file:///mnt/iso/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///mnt/iso/RPM-GPG-KEY-oracle

[iso-appstream]
name=OL9.6 ISO AppStream
baseurl=file:///mnt/iso/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///mnt/iso/RPM-GPG-KEY-oracle
```

On peut l'écrire avec `sudo tee /etc/yum.repos.d/iso.repo > /dev/null <<'EOF'` ... `EOF`, ou à la main avec `sudo vim /etc/yum.repos.d/iso.repo`. **Dans vim, ne tape pas les lignes `<<'EOF'` et `EOF`** : ce sont des instructions pour le shell, pas du contenu. Dans le fichier, elles le rendent illisible pour `dnf` (« lecture erronée », « Dépôt inconnu : iso-* »). Contrôler les `file:///` (trois barres) et `RPM-GPG-KEY-oracle` (RPM, pas TPM).

Vérifier que `dnf` lit bien l'ISO :

```bash
cat /etc/yum.repos.d/iso.repo
sudo dnf --disablerepo='*' --enablerepo='iso-*' repolist
```

Attendu : le fichier commence par `[iso-baseos]` et la commande liste exactement `iso-baseos` et `iso-appstream`, sans dépôt `ol9_*`.

La commande `dnf download` vient du paquet `dnf-plugins-core` : `rpm -q dnf-plugins-core`. S'il manque, l'installer **depuis l'ISO uniquement** pour ne pas mettre la VM à jour : `sudo dnf --disablerepo='*' --enablerepo='iso-*' install dnf-plugins-core`.

### 1a. Lot LibreOffice (depuis l'ISO, avec `--alldeps`)

```bash
mkdir -p /tmp/newbundle/libreoffice
sudo dnf download --resolve --alldeps --disablerepo='*' --enablerepo='iso-*' --destdir=/tmp/newbundle/libreoffice libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-draw libreoffice-langpack-fr libreoffice-help-fr hunspell-fr hyphen-fr mythes-fr
```

Tout sur **une seule ligne** quand on tape à la main. Pas de lignes de téléchargement affichées : le dépôt est un dossier local, `dnf` copie les fichiers sans transfert réseau.

Contrôler le lot :

```bash
ls /tmp/newbundle/libreoffice | wc -l
ls /tmp/newbundle/libreoffice | grep -E 'el9_[7-9]'
ls /tmp/newbundle/libreoffice | grep libreoffice-writer
```

Repères pour la liste ci-dessus : **301** fichiers (environ 350 Mo) ; **aucune ligne** pour le `grep el9_[7-9]` (une ligne voudrait dire qu'un dépôt en ligne s'est glissé) ; `libreoffice-writer-7.1.8.1-15.0.1.el9_5`. Le lot embarque un `java-17-openjdk-headless` (dépendance de LibreOffice), c'est normal.

Créer le fichier d'empreintes **depuis le dossier du lot** (les noms doivent être nus, sans chemin) et avec le nom exact `SHA256SUMS` (avec le S final, c'est celui que lit `verify_checksums`) :

```bash
cd /tmp/newbundle/libreoffice
sha256sum *.rpm > SHA256SUMS
sha256sum --check --quiet SHA256SUMS
echo $?
```

Attendu : aucune sortie pour `--check`, puis `0`. (Le dossier appartient à l'utilisateur, la redirection `>` fonctionne sans `sudo`.)

**Essai à blanc** sur cette VM vierge : doit lister uniquement une section `Installer`, aucune ligne `Mise à niveau`, `Rétrogradation` ni `Suppression`.

```bash
sudo dnf install --assumeno --disablerepo='*' /tmp/newbundle/libreoffice/*.rpm | tail -40
```

Repère : `Installer 81 Paquets`. Les 220 autres sont identiques à ce qui est déjà installé et ignorés.

### 1b. Lot RPM habituel (`--alldeps`, depuis l'ISO + EPEL seul)

Wireshark, jq, xterm, gettext et java headless sont sur l'ISO. Seul `inotify-tools` n'y est pas : il vient d'EPEL.

Ajouter le dépôt EPEL sur la VM A. D'abord un essai à blanc, qui doit ne montrer que `Installer 2 Paquets` (le paquet de configuration EPEL et `yum-utils`) sans aucune mise à niveau :

```bash
sudo dnf install --assumeno oracle-epel-release-el9
sudo dnf install oracle-epel-release-el9
dnf repolist --all | grep -i epel
```

Le dernier affiche l'identifiant exact du dépôt (`ol9_developer_EPEL`). Puis, en une ligne, avec cet identifiant :

```bash
mkdir -p /tmp/newbundle/rpms
sudo dnf download --resolve --alldeps --disablerepo='*' --enablerepo='iso-*' --enablerepo=ol9_developer_EPEL --destdir=/tmp/newbundle/rpms wireshark jq xterm inotify-tools gettext java-1.8.0-openjdk-headless
```

`--disablerepo='*'` coupe **tous** les dépôts, y compris les dépôts en ligne `ol9_*` actifs par défaut ; les deux `--enablerepo` ne réactivent que l'ISO et EPEL. Une seule ligne de téléchargement s'affiche : `inotify-tools`, le seul paquet qui vient d'internet.

Ne **pas** ajouter `-x "oraclelinux-release*"` : avec `--alldeps`, la chaîne `glibc` → `basesystem` → `setup` → `system-release` exige ce paquet, et l'exclure fait échouer la résolution (« filtered out by exclude filtering »).

Contrôles :

```bash
ls /tmp/newbundle/rpms | wc -l
ls /tmp/newbundle/rpms | grep -E 'el9_[7-9]'
ls /tmp/newbundle/rpms | grep -E '^(inotify|wireshark|jq|xterm|gettext|java-1.8.0)'
ls /tmp/newbundle/rpms | grep oraclelinux-release
cd /tmp/newbundle/rpms
sha256sum *.rpm > SHA256SUMS
sha256sum --check --quiet SHA256SUMS
echo $?
sudo dnf install --assumeno --disablerepo='*' /tmp/newbundle/rpms/*.rpm | tail -40
```

Repères : **266** fichiers ; aucune ligne `el9_[7-9]` ; les six paquets demandés et leurs variantes ; `oraclelinux-release-9.6-1.0.8.el9` (la même version que la VM, inoffensif) ; `echo $?` à `0` ; `Installer 33 Paquets` à l'essai à blanc.

Un essai à blanc des **deux lots dans une seule commande** échoue avec des « cannot install both X and X from @commandline » : c'est attendu, sept paquets sont présents dans les deux lots (`lua`, `tzdata-java`...). À l'installation, `main.py` lance deux transactions successives et le deuxième lot trouve ces paquets déjà installés.

### 1c. Assembler et archiver

Rassembler la structure finale **dans un dossier natif du système de fichiers** (jamais directement sur un partage `/mnt/hgfs/...` : il ne supporte pas les liens symboliques, et le JDK en contient deux).

```bash
cd /tmp/newbundle
mkdir -p opt/install
mv libreoffice opt/install/
mv rpms opt/install/
```

Le JDK et le raccourci peuvent venir de l'ancien bundle (extraits sur le disque de la VM, pas sur le partage) :

```bash
tar -xf /chemin/ancien/bundle_install.tar.gz opt/install/java opt/install/desktop
find opt/install/java -type l | wc -l
```

Attendu : le dernier compte **2** liens symboliques. Sans ancien bundle : `mkdir -p opt/install/desktop opt/install/java`, puis copier les `.desktop` et le dossier du JDK.

Créer l'archive et la contrôler :

```bash
tar czf /tmp/bundle_install.tar.gz opt
tar tzf /tmp/bundle_install.tar.gz | grep -E '^opt/install/[^/]+/$'
tar tzf /tmp/bundle_install.tar.gz | grep -c '\.rpm$'
ls -lh /tmp/bundle_install.tar.gz
sha256sum /tmp/bundle_install.tar.gz
```

Attendu : 4 dossiers (`libreoffice`, `rpms`, `desktop`, `java`), **567** RPM (301 + 266), environ 700 Mo. **Noter l'empreinte** : on la recalcule après chaque transfert.

## 2. Transférer sur la machine cible

Il faut amener deux choses : le **bundle** (les données) et le **code** (`scriptInstallApps.zip` : les `.py` et `config.json`). Le bundle ne contient pas le code. Utiliser le code le plus récent, pas une ancienne copie.

### Dossier partagé VMware

Dans VMware, ajouter pour la VM un dossier partagé de l'hôte, en « Toujours activé ». Dans la VM :

```bash
vmware-hgfsclient
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o subtype=vmhgfs-fuse,allow_other
ls /mnt/hgfs
```

Le premier doit afficher le nom du partage. Ce montage ne survit pas au redémarrage. N'y déposer que des **fichiers uniques** (l'archive), jamais une arborescence avec des liens symboliques.

### Clé USB

Brancher la clé : `lsblk` montre son point de montage, du type `/run/media/<utilisateur>/<nom de la clé>`. Utiliser la touche Tab pour compléter les chemins. Éjecter proprement la clé côté Windows avant de la débrancher.

### Dans les deux cas : copier sur le disque de la cible et contrôler

```bash
mkdir ~/install
cp <source>/bundle_install.tar.gz <source>/scriptInstallApps.zip ~/install/
cd ~/install
sha256sum bundle_install.tar.gz
unzip -q scriptInstallApps.zip
ls scriptInstallApps
python3 --version
```

Attendu : l'empreinte **identique** à celle notée en 1c, les 13 fichiers du projet (12 `.py` et `config.json`), et `Python 3.9.x`. Attention : le `config.json` du zip écrase celui qu'on aurait déjà adapté sur la machine.

## 3. Adapter `config.json`

Le fichier livré contient déjà les six extensions GNOME validées. Il reste à régler :

```json
{
  "libreoffice_rpm_dir": "/opt/install/libreoffice",
  "rpm_dir": "/opt/install/rpms",
  "java_src_dir": "/opt/install/java",
  "java_version": "8.0.392-tem",
  "desktop_src_dir": "/opt/install/desktop",
  "gnome_extensions": ["uuid-1@exemple.com", "uuid-2@exemple.com"],
  "opt_app_dirs": ["/opt/nom-app-1", "/opt/nom-app-2"]
}
```

- `gnome_extensions` : les identifiants exacts des extensions à activer. Les lister avec `gnome-extensions list`.
- `opt_app_dirs` : les dossiers d'applis sous `/opt/` à passer en 755 récursif (dossiers et fichiers). **Dans le fichier livré, la valeur `/opt/install` est un placeholder** : mettre le vrai dossier de l'appli.

Éditer avec `vim ~/install/scriptInstallApps/config.json` (astuce : `/exemple` puis `ci[` remplace tout ce qui est entre les crochets). Puis valider :

```bash
python3 -m json.tool ~/install/scriptInstallApps/config.json
grep -oE '[a-z.-]+@[a-z.-]+' ~/install/scriptInstallApps/config.json | sort > /tmp/cfg.txt
gnome-extensions list | sort > /tmp/real.txt
diff /tmp/cfg.txt /tmp/real.txt
```

`json.tool` réaffiche le fichier mis en forme, ou signale la ligne fautive. `diff` ne doit **rien** afficher : les identifiants de la config sont exactement ceux de la liste réelle.

## 4. Lancer l'installation

Un seul point d'entrée, qui déploie le bundle puis lance tout le reste. **Toujours depuis le dossier du projet** (`config.json` est lu par rapport au dossier courant) :

```bash
cd ~/install/scriptInstallApps
sudo python3 install.py ~/install/bundle_install.tar.gz
```

À l'écran : les 4 lignes de déploiement (`opt/install/<nom>/ -> /opt/install/<nom>`), puis **plusieurs minutes de silence** (la sortie de `dnf` est mise de côté, on ne la voit qu'en cas d'erreur), puis la question « Créer un compte utilisateur ? ». Pas d'avertissement `RuntimeWarning`, pas de ligne « Module Python 'rpm' absent ». Sur un poste vierge, aucune ligne « Ignoré ». Contrôler ensuite le code de retour :

```bash
echo $?
```

Attendu : `0`. Un traceback indique l'étape qui a échoué ; son dernier `RuntimeError` contient la sortie d'erreur de `dnf`.

### Lancer en deux phases (option `--phase`)

Par défaut, `install.py` fait tout d'un coup (`--phase all`). On peut séparer la partie sans interaction de la création de comptes, qui demande quelqu'un devant le clavier :

```bash
sudo python3 install.py ~/install/bundle_install.tar.gz --phase provision
sudo python3 install.py ~/install/bundle_install.tar.gz --phase accounts
```

- `provision` : déploie le bundle et fait toute l'installation **sans poser de question**.
- `accounts` : **seulement** la création de comptes, sans toucher au bundle (rien n'est vidé ni recopié). L'argument de l'archive reste obligatoire, mais n'est pas ouvert.

Ce découpage sert au premier démarrage de l'ISO personnalisée : le reste tourne sans surveillance, et les comptes se créent à la console.

### Poste avec un profil de durcissement (OpenSCAP)

Si la variable d'environnement `OL96_HARDENING_PROFILE` est définie avec un nom de profil (CIS, STIG...), l'étape 4 ci-dessous (assouplissement de `pwquality.conf`) est **sautée** : OpenSCAP a déjà durci ce fichier et l'installeur ne l'écrase pas. Variable absente ou égale à `none` : comportement habituel.

### Ordre d'exécution (celui de `main.py`)

0. `deploy_bundle.py` : extraction de l'archive, vidage puis recopie de `opt/install/{libreoffice,rpms,desktop,java}` (jamais de mélange avec un bundle précédent)

Partie sans interaction (`--phase provision`) :

1. Vérification SHA256 puis installation de LibreOffice, en premier et dans sa propre transaction `dnf`, avec contrôle final `rpm -q`
2. Vérification SHA256 puis installation des autres RPM (`dnf install -y --disablerepo=*`). Pour les deux lots, les fichiers plus anciens qu'un paquet déjà installé sont écartés
3. Déploiement du JDK Temurin dans `/opt/java/<version>` (liens symboliques conservés), `JAVA_HOME` et `PATH` via `/etc/profile.d/java.sh`
4. Assouplissement de `/etc/security/pwquality.conf` (minlen=5, reste à 0, usercheck=0 pour autoriser le username comme mot de passe), sauf profil de durcissement actif
5. Copie des `.desktop` vers `/usr/share/applications/` (chmod 644)
6. Activation des extensions GNOME par défaut système (dconf, `/etc/dconf/db/local.d/`)
7. `chmod 755` récursif sur les dossiers `/opt/` listés (les liens symboliques sont sautés)

Partie interactive (`--phase accounts`) :

8. Création d'un ou plusieurs comptes locaux (username, mot de passe masqué, changement forcé à la prochaine connexion en option, ajout au groupe `wheel` en option) — pas piloté par `config.json`, pas de mot de passe stocké dans un fichier

`deploy_bundle.py`, `main.py`, `libreoffice_setup.py` et `rpm_installer.py` restent utilisables séparément pour rejouer une seule étape.

## 5. Vérifications après installation

Les commandes de ce paragraphe ne modifient rien.

```bash
rpm -q libreoffice-core wireshark jq xterm gettext inotify-tools java-1.8.0-openjdk-headless
sudo dnf check
rpm -qa | wc -l
```

Attendu : les sept paquets installés, `dnf check` sans ligne de problème. Sur la VM de test partie d'une installation ISO, le total passe de **1224 à 1326** paquets : un écart notable indiquerait qu'un lot a changé.

**Java.** Il y a trois Java sur le poste (le Temurin de `/opt/java`, le `-headless` du lot RPM, et un Java 17 tiré par LibreOffice) :

```bash
bash -lc 'echo $JAVA_HOME; java -version'
java -version
find /opt/java -type l | wc -l
ls -l /opt/java/8.0.392-tem/jre/lib/amd64/server/libjsig.so
```

- `bash -lc` ouvre un shell **de connexion** (lit `/etc/profile.d`) : attendu `/opt/java/8.0.392-tem` et un Java 1.8.0_392 Temurin. Une session graphique GNOME se comporte de la même façon.
- Un `java -version` dans un terminal **ouvert avant** l'installation, ou un service systemd/cron, passe par `/usr/bin/java` géré par `alternatives` : en mode automatique, c'est le Java 17 qui l'emporte. Pour en fixer un : `sudo alternatives --config java`.
- `find ... -type l | wc -l` doit donner **2**, et `libjsig.so` doit apparaître comme un lien (`->`).
- Le Java RPM `-headless` ne peut **pas** ouvrir de fenêtre (`HeadlessException`) : une appli à interface graphique doit utiliser le Temurin.

**Raccourci, GNOME, mots de passe, droits :**

```bash
ls -l /usr/share/applications/cslab.desktop
cat /etc/dconf/db/local.d/00-extensions
ls -l /etc/dconf/db/local
grep -vE '^(#|$)' /etc/security/pwquality.conf
ls -ld /opt/install /opt/install/rpms
```

Attendu : `-rw-r--r--` sur le raccourci ; les extensions listées dans le fichier texte **et** un fichier binaire `/etc/dconf/db/local` daté de l'installation (preuve que `dconf update` a tourné) ; onze lignes actives dans `pwquality.conf` avec `minlen = 5` et `usercheck = 0` ; `drwxr-xr-x`.

**Comptes et session graphique.** Le test qui compte pour GNOME est un compte **neuf** : `dconf read` sur un compte déjà utilisé affiche son propre réglage, pas la valeur par défaut posée par le script.

```bash
id usertest
sudo chage -l usertest
sudo -l -U usertest
```

Attendu pour un compte créé avec changement forcé et `wheel` : `10(wheel)`, « password must be changed », `(ALL) ALL`. Pour un compte simple : pas de `wheel`, une vraie date de changement, et `sudo -l -U` répond qu'il n'est pas autorisé.

Puis se connecter à l'écran graphique avec le compte de test : GNOME impose le changement de mot de passe (un mot de passe de 4 caractères est refusé, le nom d'utilisateur lui-même est accepté) ; dans un terminal, `gnome-extensions list --enabled` doit lister toutes les extensions de la config, et `sudo whoami` répondre `root` pour le compte `wheel`.

## 6. Poste déjà déployé avec l'ancien bundle : ajouter LibreOffice seul

Les postes déployés avant LibreOffice ont reçu des paquets plus récents que l'ISO 9.6 (par exemple `tzdata-java` 2026b). On leur ajoute LibreOffice avec un **pack autonome**, sans refaire tout le bundle.

**Ne jamais lancer `install.py` sur un poste déjà en production** : il vide `/opt/install`, recopie le bundle, supprime puis recopie le JDK de `/opt/java`.

Fabriquer le pack depuis le bundle (sur la VM, ou n'importe quel Linux) :

```bash
mkdir libreoffice_hors_bundle
tar -xzf bundle_install.tar.gz -C libreoffice_hors_bundle --strip-components=2 opt/install/libreoffice
cp libreoffice_setup.py rpm_installer.py libreoffice_hors_bundle/
tar czf libreoffice_hors_bundle.tar.gz libreoffice_hors_bundle
sha256sum libreoffice_hors_bundle.tar.gz
```

`--strip-components=2` retire `opt/install/` des chemins de l'archive, pour qu'il reste `libreoffice/...`. Noter l'empreinte. Le pack contient `libreoffice/` (301 RPM et `SHA256SUMS`) et les deux seuls scripts nécessaires.

Sur le poste, après transfert (clé USB) :

```bash
cd ~
sha256sum libreoffice_hors_bundle.tar.gz
tar -xzf libreoffice_hors_bundle.tar.gz
cd ~/libreoffice_hors_bundle/libreoffice
sha256sum --check --quiet SHA256SUMS
echo $?
```

Attendu : l'empreinte du pack identique, puis `0`. Photo « avant » pour prouver qu'aucun paquet existant n'est abîmé :

```bash
rpm -q tzdata-java jq lksctp-tools lua javapackages-filesystem
rpm -qa | wc -l
```

Essai à blanc (la sortie va dans un fichier : si `dnf` signale un problème, il l'affiche tout en haut et `tail` le couperait) :

```bash
sudo dnf install --assumeno --disablerepo='*' ~/libreoffice_hors_bundle/libreoffice/*.rpm > ~/dryrun.txt 2>&1
tail -40 ~/dryrun.txt
grep -E 'Problème|Rétrogradation|Suppression|Mise à niveau' ~/dryrun.txt
```

Attendu : seulement `Installer N Paquets`, aucune ligne pour le `grep`. Si `dnf` signale un conflit avec un paquet installé plus récent, `install_rpms` l'écarte tout seul au moment de l'installation (ligne « Ignoré, version plus récente déjà installée »). Installer :

```bash
cd ~/libreoffice_hors_bundle
sudo python3 libreoffice_setup.py ~/libreoffice_hors_bundle/libreoffice
```

Plusieurs minutes de silence, puis `LibreOffice installé.`. Contrôles : les cinq paquets de la photo « avant » **inchangés**, le total augmenté (environ 80 sur un poste vierge, un peu moins sur un poste de l'ancien bundle, qui a déjà certaines dépendances), et

```bash
rpm -q libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-draw libreoffice-langpack-fr
sudo dnf check
bash -lc 'java -version'
```

puis ouvrir Writer et lancer l'application métier : elle doit fonctionner comme avant. Sur un poste physique il n'y a pas de snapshot : si quelque chose cloche, `sudo dnf history list | head -3` donne le numéro de la transaction, et `sudo dnf history undo <numéro>` la défait.

## 7. Jeu de validation d'un nouveau bundle

À dérouler sur une VM **vierge** (snapshot avant installation). Chaque ligne a son résultat attendu.

| Étape | Commande | Attendu |
|---|---|---|
| Intégrité du transfert | `sha256sum bundle_install.tar.gz` | Empreinte notée en 1c |
| Déploiement seul | `sudo python3 deploy_bundle.py ~/install/bundle_install.tar.gz` | 4 lignes, aucun avertissement |
| Après déploiement | `ls /opt/install/libreoffice \| wc -l` et `ls /opt/install/rpms \| wc -l` | `302` et `267` |
| Empreintes déployées | `sha256sum --check --quiet SHA256SUMS` dans chaque lot, puis `echo $?` | `0` |
| LibreOffice seul | `sudo python3 libreoffice_setup.py` | `LibreOffice installé.` |
| PDF headless | `echo test > /tmp/t.txt`, puis `soffice --headless --convert-to pdf --outdir /tmp /tmp/t.txt` | PDF de quelques ko |
| Installation complète | `sudo python3 install.py ~/install/bundle_install.tar.gz` puis `echo $?` | `0`, pas de traceback |
| Nombre de paquets | `rpm -qa \| wc -l` | `1326` (parti de `1224`) |
| Liens du JDK | `find /opt/java -type l \| wc -l` | `2` |
| Comptes | `id`, `chage -l`, `sudo -l -U` d'un compte `wheel` et d'un compte simple | Voir paragraphe 5 |
| Session graphique, compte neuf | `gnome-extensions list --enabled` | Toutes les extensions de la config |
| Mot de passe | Changement forcé à la première connexion | 4 caractères refusés, nom d'utilisateur accepté |

Ensuite, sur un poste réel de l'ancien bundle : le paragraphe 6.

## 8. Pièges déjà rencontrés

- **`sudo cmd > fichier`** : la redirection `>` n'est **pas** exécutée par `sudo`, elle s'exécute avec les droits du shell courant. Utiliser `cmd | sudo tee fichier`, ou un dossier qui appartient à l'utilisateur.
- **`--allowerasing`** peut faire proposer à `dnf` de désinstaller des paquets protégés (`dnf`, `yum`) si le lot contient des doublons de composants système : c'est le signe qu'il faut nettoyer le lot, pas forcer le flag.
- **`dnf download --alldeps` depuis les dépôts en ligne** ramène des versions plus récentes que l'OS (`oraclelinux-release` qui saute de 9.6 à 9.7 ou 9.8). Il n'est sûr que si les dépendances viennent de l'ISO 9.6 : d'où `--disablerepo='*'` et `--enablerepo` ciblés. Ne **pas** ajouter `-x "oraclelinux-release*"` avec `--alldeps`.
- **Un paquet oublié dans le bundle ne se voit pas à l'installation** (tout passe) mais sur le terrain, c'est ainsi que LibreOffice a manqué. Avant d'expédier, relire la liste des paquets demandés et vérifier avec `rpm -q` sur une VM vierge. Le contrôle final de `libreoffice_setup.py` et le dossier `libreoffice` **obligatoire** dans `DESTINATIONS` sont là pour que cet oubli devienne bruyant.
- **Un poste de l'ancien bundle contient des paquets plus récents que l'ISO** (`tzdata-java` 2026b, Java 1.8.0.492...). Sans le garde-fou de `install_rpms`, `dnf` répondait « cannot install both tzdata-java-2025a from @commandline and tzdata-java-2026b from @System » et abandonnait, sans rien installer.
- **Ne jamais construire ni extraire une arborescence avec des liens symboliques (JDK) sur un partage `/mnt/hgfs/...`** : il ne les supporte pas (« Operation not supported »). Passer par un fichier archive unique, puis extraire sur le disque de la VM.
- **Les montages ne survivent pas au redémarrage** : ni `/mnt/iso`, ni `/mnt/hgfs`. Les refaire avant de relancer un téléchargement ou un transfert.
- **Deux lots, un même paquet** : `dnf install` d'un coup sur les deux dossiers échoue (« cannot install both »). L'installation les passe en deux transactions successives.
- **Un nom de fichier mal tapé ne se voit pas** : `SHA256SUM` au lieu de `SHA256SUMS` fait planter `verify_checksums` sur un `FileNotFoundError` au début de l'installation. `TPM` au lieu de `RPM` dans `gpgkey` n'apparaît qu'au téléchargement. Relire avec `ls | grep SHA` et `grep gpgkey`.
- **Fautes de frappe courantes** : `$` à la place de `*` dans `*.rpm` (« Aucun fichier »), `rpm - q` avec un espace (aide de `rpm`), `vmghfs` pour `vmhgfs`, `fin` pour `find`, `1` pour `l` dans `-type l`. Un message « commande introuvable » indique un nom de commande mal écrit, « option invalide » une option mal écrite.
- **Le raccourci en 644** est posé par `shortcuts.copy_desktop_files` : le vérifier avec `ls -l /usr/share/applications/*.desktop` (avec un `s` à `applications`) plutôt que de le refaire à la main.
- **Le Java `-headless` ne peut pas afficher de fenêtre** : une application graphique doit tourner avec le Temurin (voir paragraphe 5).
