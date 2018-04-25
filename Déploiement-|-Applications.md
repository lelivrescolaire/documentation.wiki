1. [Android](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/D%C3%A9ploiement-%7C-Applications#android)
2. [iOS](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/D%C3%A9ploiement-%7C-Applications#ios)
3. [Desktop (Windows, Mac, Linux)](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/D%C3%A9ploiement-%7C-Applications#desktop-pc-mac-linux)
3. [URL Scheme](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/D%C3%A9ploiement-%7C-Applications#url-scheme)

---

# Android

## Tutoriels vidéos

Des tutoriels vidéos ont été réalisées pour vous aider lors du déploiement de vos manuels numériques. En plus de ces tutoriaux, n'hésitez pas à consulter la documentation détaillée ci dessous.

- **Installation manuelle** : https://www.youtube.com/watch?v=0j03nXs6mAU&index=8&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v
- **Airwatch** : https://www.youtube.com/watch?v=CC2kGDODG2M&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v&index=1
- **Kwartz** : https://www.youtube.com/watch?v=fiQ-RHSMwL8&index=4&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v
- **Sqool** : https://www.youtube.com/watch?v=mD5GsDY7qvs&index=5&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v

## Installation de l'appli

1. [depuis le Play Store](https://play.google.com/store/apps/developer?id=Lelivrescolaire.fr) – le plus simple
1. avec un système de MDM, à partir de l'APK, téléchargée depuis http://build.lelivrescolaire.fr/tablette/android/latest
1. depuis un lien Bitrise (interne uniquement)
1. un build debug envoyé par un développeur – à éviter (interne uniquement)

Si l'installation échoue, il se peut que ce soit parce que plusieurs utilisateurs sont déclarés sur la tablette. Aller dans Android > Paramètres > Applications et vérifier que toutes les applications LLS sont bien désinstallées pour tous les utilisateurs

## Installation des données

### depuis le Play Store

L'OBB est téléchargé et installé automatiquement par le Play Store au cours de l'installation de l'application. Dans des cas exceptionnels, si le fichier n'est plus sur la tablette, l'application le retélécharge depuis le Play Store au lancement.

Sur les versions récentes d'Android (6 et suivantes), l'application demande l'autorisation d'accéder au données au premier lancement.

### sur carte SD amovible

Pour simplifier le déploiement des données pour de grand parcs de tablettes lorsque l'accès internet est limité et qu'il n'y a pas de système de téléadministration (MDM) sur site, les données peuvent être placées sur une carte SD amovible.

1. sur la carte SD, créez un dossier nommé `data` (sans majuscule ni espace) à la racine
1. télécharger les données depuis http://build.lelivrescolaire.fr/tablette/android/latest
1. vous avez le choix entre télécharger chaque fichier OBB séparément (pour chaque application) ou sélectionner un "pack", un zip qui contient plusieurs OBB groupés par niveau ou matière
1. [vérifier le md5](http://www.droidviews.com/check-md5sum-of-a-file-on-windows-mac-and-linux/) des données téléchargées
1. extraire les données
    1. si vous avez téléchargé un pack, extrayez-le
    1. extrayez chaque fichier OBB (selon le logiciel utilisé pour l'extraction, vous aurez besoin de renommer le fichier `.obb` en `.zip`) vers le dossier `data` de la carte SD ; il est normal que certains fichiers soient présents dans plusieurs OBB, autorisez l'écrasement des doublons

Vous devez aboutir à une organisation sur la carte SD ressemblant à :

```bash
racine de la carte SD
├── data
│   ├── book-NNNNN
│   │   ├── book.json
│   │   ├── chapter-…
│   │   ├── chapter-…
│   │   ├── chapters.json
│   │   ├── media
│   │   └── pageindex.json
│   ├── book-MMMMM
│   │   └── …
│   ├── books.json
│   ├── covers
│   │   └── …
│   ├── crypt.txt
│   ├── expertises.json
│   ├── levels.json
│   ├── skillitems.json
│   ├── skilllevels.json
│   ├── skills.json
│   ├── subjects.json
│   └── themes.json
```

La carte SD peut être dupliquée pour qu'un exemplaire soit placé dans chaque tablette.

### par commandes MDM

Si la flotte de tablettes est gérée par un environnement MDM :

1. télécharger les données depuis http://build.lelivrescolaire.fr/tablette/android/latest
1. vous avez le choix entre télécharger chaque fichier OBB séparément (pour chaque application) ou sélectionner un "pack", un zip qui contient plusieurs OBB groupés par niveau ou matière
1. [vérifier le md5](http://www.droidviews.com/check-md5sum-of-a-file-on-windows-mac-and-linux/) des données téléchargées
1. placez les fichiers ZIP et/ou OBB sur un serveur interne accessible par HTTP(s) ou sur une carte SD ou clé USB pouvant être lue depuis chaque tablette
1. installez les applications (méthode propre à chaque MDM)
1. trouvez l'URL des fichiers de données
    1. si les fichiers sont sur un serveur, c'est l'URL, vous devez la fournir à la commande MDM [au format URL-encodé](https://meyerweb.com/eric/tools/dencoder/), vous devez obtenir quelque chose comme `http%3A%2F%2Fmonserveur%2FLLS_5e.zip`
    1. si les fichiers sont sur une carte SD ou clé USB, vous pouvez utiliser la commande MDM `pick-path` pour pouvoir sélectionner le paramêtre manuellement
1. déclanchez l'installation des données par la commande MDM:
    1. `install-all` pour les ZIPs
    1. `install` pour les OBB

# iOS

L'installation sur iOS se fait simplement en récupérant les applications depuis le store. Chaque application contient l'ensemble du contenu nécessaire, il n'y a donc aucun contenu à récupérer une fois l'installation effectuée.

Pour faciliter le déploiement sur des flottes de devices, vous pouvez utiliser les schémas d'URL présentés à la section suivante.

Des tutoriels vidéos ont été réalisées pour différentes plateformes afin de montrer le déroulement d'un déploiement via MDM : 
- Airwatch : https://www.youtube.com/watch?v=1O345RCfwvE&index=2&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v
- Jamf Pro / Casper Suite : https://www.youtube.com/watch?v=PjNuUVu6Cio&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v&index=3

Voici également un tutoriel vidéo pour une installation manuelle : https://www.youtube.com/watch?v=nid_xGFfSB4&list=PLrkh0FrxZNQ9xR61ddd0A9kL8K6yt4a7v&index=9

# Desktop (Windows, Mac, Linux)

_En cours de rédaction._

# URL Scheme

Les applications Lelivrescolaire.fr offrent plusieurs commandes mdm sous le format lelivrescolaire://mdm/[command_name]. Certaines commandes nécessitent des paramètres. Le format est alors : lelivrescolaire://mdm/[command_name]?[paramètres]. 
Exemple : lelivrescolaire://mdm/licence_auth?code=1234

Pour Android, notez que le préfixe https://mdm.lelivrescolaire.fr/ marche également. Cela donne, par exemple, https://mdm.lelivrescolaire.fr/licence_auth?code=1234

Une fois lancée, la commande est effective pour toutes les applications Lelivrescolaire : celles que vous avez déjà installées et celles que vous allez installer plus tard. Pour cibler une application spécifique voir la partie 'Lancer une commande MDM sur une application spécifique'.

## Liste des commandes disponibles

### Activation d'une licence par code : `licence_auth`
Permet de connecter un code licence sur la tablette. 
- **Paramètre :** le code licence (code)
- **Exemple :** lelivrescolaire://mdm/licence_auth?code=1234

### Connexion à un compte Lelivrescolaire.fr : `connect`
Connecte le compte Lelivrescolaire de l'utilisateur spécifié
- **Paramètres :** mail ou login de l'utilisateur (username) + son mot de passe (password)
- **Exemple :**  lelivrescolaire://mdm/connect?username=eleve@mail.com&password=motdepasse

Pour rappel, la connexion à un compte Lelivrescolaire.fr est valable pour l'ensemble des applications sur la tablette.

### Chainage de l'activation de licence et de la connexion au compte : `licence_auth/connect`
Vous pouvez enchaîner l'action de licence avec l'action de connection de l'utilisateur en donnant les deux commandes en même temps.
- **Paramètres :** le code licence (code) + mail ou login de l'utilisateur (username) + son mot de passe (password) 
- **Exemple :** lelivrescolaire://mdm/licence_auth/connect?code=1234&username=eleve@mail.com&password=123motdepasse

### Lancer une période d'essai : `trial`
Commence une période d'essai pour l'utilisateur spécifié. Si l'utilisateur n'a pas encore de compte Lelivrescolaire.fr, la commande va automatiquement en créer un.
- **Paramètres :** mail de l'utilisateur (username) + son mot de passe (password)
- **Exemple :** lelivrescolaire://mdm/trial?email=eleve@mail.com&password=123motdepasse

### Déconnexion de licence : `logout_license`
Désactive les licences de cette tablette
- **Paramètre optionnel :** le code licence (code) pour cibler un code licence particulier
- **Exemple :** lelivrescolaire://mdm/logout_license ou lelivrescolaire://mdm/logout_license?code=1234

### Déconnexion d'un compte utilisateur : `logout_lls`
Déconnecte l'utilisateur des applications Lelivrescolaire
- **Paramètre :** aucun
- **Exemple :** lelivrescolaire://mdm/logout_lls

### Installation des données d'applications Android : `install` et `install_all`
Installe les fichiers d'extension .obb
- **Paramètre :** path (doit être url-encodé et contenir le scheme (http(s) ou file). Pour la commande install, il s'agit de l'OBB pour un seul livre. Pour install_all, il s'agit d'un zip qui contient les OBB des livres à installer, déjà placés dans les répertoires convenables.
- **Exemple :** lelivrescolaire://mdm/install?path=file%3A%2F%2F%2Fsdcard%2FDownload%2Fan5.obb
lelivrescolaire://mdm/install_all?path=file%3A%2F%2F%2Fsdcard%2FDownload%2Fall.zip

## Lancer une commande MDM sur une application spécifique

Dans certaines situations particulières, vous voudrez cibler une application précise. Dans ce cas là, vous pouvez utiliser la forme lelivrescolaire-[Identifiant de l'application]://mdm/[command_name]. 
Exemple : lelivrescolaire-1329481://mdm/logout_license.

Les identifiants de livre se trouvent ici : https://docs.google.com/spreadsheets/d/1PN1ZZqXmczl75W6lnGY-ZzpyktzLpIOdCwHhjO2OUDs

Notez que vous pouvez aussi utiliser le prefixe : lelivrescolaire-EN6://mdm/[command_name] ou lelivrescolaire-an6_2017://mdm/[command_name] sur Android.