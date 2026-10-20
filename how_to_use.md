# Mode d'emploi express - bundle complet

Installer un poste Oracle Linux 9.6 **neuf** : copier, lancer, créer un utilisateur, c'est tout.

**À savoir avant de commencer :** à faire uniquement sur un poste **tout juste installé**. Ne jamais lancer sur un poste déjà utilisé. Pour ajouter seulement LibreOffice à un poste déjà utilisé, voir « Mode d'emploi express - LibreOffice seulement » plus bas.

## Ce qu'il vous faut

- Une clé USB avec deux fichiers : `bundle_install.tar.gz` et `scriptInstallApps.zip`
- Un poste Oracle Linux 9.6 neuf, et un compte qui a les droits administrateur (`sudo`)

## Étape 1 : copier les fichiers

Dans l'explorateur de fichiers, créez un dossier nommé `install` dans votre dossier personnel, puis copiez-collez dedans les deux fichiers de la clé USB.

## Étape 2 : ouvrir un terminal

Appuyez sur la touche Windows de votre clavier, tapez `terminal`, puis Entrée.

## Étape 3 : dézipper le programme

```
cd ~/install
```

```
unzip -q scriptInstallApps.zip
```

Si rien ne s'affiche, c'est que c'est bon.

## Étape 4 : lancer l'installation

```
cd ~/install/scriptInstallApps
```

```
sudo python3 install.py ~/install/bundle_install.tar.gz
```

- Le terminal vous demande votre mot de passe. **Rien ne s'affiche quand vous le tapez**, c'est normal. Validez avec Entrée.
- Quelques lignes `opt/install/... -> ...` apparaissent, puis **plus rien pendant 5 à 15 minutes**. C'est normal : ne fermez pas le terminal.

## Étape 5 : créer un utilisateur

Quand le terminal affiche `Créer un compte utilisateur ? (o/N) :`, répondez aux questions :

| Question | Votre réponse |
|---|---|
| Créer un compte utilisateur ? | **o**, puis Entrée |
| Nom d'utilisateur | par exemple **jdupont** (en minuscules, sans espace) |
| Mot de passe temporaire | à choisir (rien ne s'affiche en le tapant) |
| Forcer le changement de mot de passe ? | **1** (recommandé) |
| Ajouter au groupe wheel (sudo) ? | **1** pour un administrateur, sinon Entrée |

La question « Créer un compte utilisateur ? » revient : répondez **o** pour un autre compte, ou **N** pour terminer.

## C'est fini

L'installation est terminée quand le terminal rend la main (la ligne de commande réapparaît), sans message d'erreur.

- À sa première connexion, la personne doit choisir son propre mot de passe.
- Pour votre propre compte, fermez puis rouvrez votre session pour que Java soit pris en compte.

**Si vous voyez le mot `Traceback` ou `RuntimeError` :** prenez l'écran en photo, ne relancez rien, et prévenez l'équipe.

## Plus tard : ajouter un utilisateur

```
cd ~/install/scriptInstallApps
```

```
sudo python3 accounts.py
```

Répondez aux questions comme à l'étape 5 (un compte à chaque lancement).

# Mode d'emploi express - LibreOffice seulement

Ajouter LibreOffice à un poste Oracle Linux 9.6 **déjà installé** : copier, lancer, c'est tout.

**À savoir avant de commencer :** cette procédure n'installe que LibreOffice. Elle ne touche ni à vos applications, ni à vos comptes, ni à vos réglages. Elle sert aux postes déjà utilisés ; pour un poste neuf, suivez le mode d'emploi complet ci-dessus.

## Ce qu'il vous faut

- Une clé USB avec un fichier : `libreoffice_hors_bundle.zip`
- Un compte qui a les droits administrateur (`sudo`)
- Environ 2 Go d'espace libre sur le disque

## Étape 1 : copier le fichier

Dans l'explorateur de fichiers, copiez-collez `libreoffice_hors_bundle.zip` de la clé USB dans votre dossier personnel.

## Étape 2 : ouvrir un terminal

Appuyez sur la touche Windows de votre clavier, tapez `terminal`, puis Entrée.

## Étape 3 : dézipper le programme

```
cd ~
```

```
unzip -q libreoffice_hors_bundle.zip
```

Si rien ne s'affiche, c'est que c'est bon.

## Étape 4 : lancer l'installation

```
cd ~/libreoffice_hors_bundle
```

```
sudo python3 libreoffice_setup.py ~/libreoffice_hors_bundle/libreoffice
```

- Le terminal vous demande votre mot de passe. **Rien ne s'affiche quand vous le tapez**, c'est normal. Validez avec Entrée.
- **Rien ne s'affiche pendant 5 à 15 minutes.** C'est normal : ne fermez pas le terminal.
- Une ou deux lignes commençant par `Ignoré, version plus récente déjà installée` peuvent apparaître : c'est normal, ce n'est pas une erreur.

## C'est fini

L'installation est terminée quand le terminal affiche **LibreOffice installé.**

- Pour vérifier : appuyez sur la touche Windows, tapez `writer`, puis Entrée. LibreOffice Writer doit s'ouvrir.
- Vous pouvez ensuite supprimer, dans l'explorateur de fichiers, le fichier `libreoffice_hors_bundle.zip` et le dossier `libreoffice_hors_bundle` pour libérer environ 700 Mo.

**Si vous voyez le mot `Traceback` ou `RuntimeError` :** prenez l'écran en photo, ne relancez rien, et prévenez l'équipe.
