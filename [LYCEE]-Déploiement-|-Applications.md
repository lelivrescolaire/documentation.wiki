
1. [Android](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/%5BLYCEE%5D-D%C3%A9ploiement-%7C-Applications#android)
2. [iOS](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/%5BLYCEE%5D-D%C3%A9ploiement-%7C-Applications#ios)
3. [Desktop (Windows, Mac, Linux)](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/%5BLYCEE%5D-D%C3%A9ploiement-%7C-Applications#desktop-windows-mac-linux)
3. [URL Scheme](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/%5BLYCEE%5D-D%C3%A9ploiement-%7C-Applications#url-scheme)

---

# Android

## Tutoriels vidéos

## Installation de l'appli

## Installation des données

### depuis le Play Store



### sur carte SD amovible



### par commandes MDM



# iOS


# Desktop (Windows, Mac, Linux)



# URL Scheme

Les applications Lelivrescolaire.fr offrent plusieurs commandes "URL Scheme" sous le format `lls://commands/[command_name]`. Certaines commandes nécessitent des paramètres. Le format est alors : `lls://commands/[command_name]?[paramètres]`. 

Exemple : `lls://commands/license-activate?code=1234`

Pour Android, notez que le préfixe https://mdm.lls.fr/ marche également. Cela donne, par exemple, https://mdm.lls.fr/license-activate?code=1234

## Chainage des commandes

Il est possible de chainer des commandes pour les exécuter dans un certain ordre.

Si je souhaite :

1. Connecter l'utilisateur dont le nom d'utilisateur est `test` et le mot de passe `pswd`
2. Ouvrir le manuel `847623278`

Je peux exécuter la commande :
```
lls://commands/user-login/resource-open?username=test&password=pswd&bookId=847623278
```
## Format de paramètres

* les valeurs numériques et strings sont passées telles quelles (`bookId=123`, `username=agnan`)
* les listes sont passées avec une syntaxe de tableaux JSON (`bookIds=[1,3,5]`)

## Liste des commandes disponibles

1. [Charger des contenus de manuels ]()
2. [Supprimer des contenus de manuels]()
3. [Mettre à jour des contenus de manuels]()
4. [Remise à 0 (reset) de l'application]()
5. [Mettre à jour des contenus de manuels]()
6. [Ouvrir un manuel, une page ou un document]()
7. [Activer une licence]()
8. [Désactiver une licence]()
9. [Connecter un utilisateur]()
10. [Déconnecter un utilisateur]() 

### Commandes relatives au contenu

#### Charger du contenu : `lls://commands/content-load`

Paramètres :
- `bookIds`  | _optional_ | Array\<Int> : liste des IDs des manuels à télécharger dans le cas d'un chargement souhaité en mode "online"
- `path` | _optional_ | String : lien vers un dossier contenant les ZIPs de contenu à traiter par l'application. Tous les schémas d'URLs sont à priori disponibles : `http(s)://`, `file://`, `sd://`. Les ZIPs doivent être nommés sous la forme `<ID_BOOK>.zip`, par exemple `28362233.zip`.

Fonctionnement :

1. Si aucun paramètre n'est renseigné, l'application va lire la licence courante et télécharger tous les manuels de cette licence. Si aucune licence n'est disponible, la commande indique qu'elle ne peut pas être exécutée.
2. Si le paramètre `bookIds` est renseigné, l'application va télécharger tous les contenus correspondant à ces manuels.
3. Si le paramètre `path` est renseigné, l'application va récupérer l'ensemble des fichiers `.zip` disponibles dans le dossier cible, et les traiter pour intégrer les contenus.

#### Supprimer du contenu : `lls://commands/content-destroy`

Paramètres :
- `bookIds`  | _required_ | Array\<Int> : liste des IDs des manuels à télécharger dans le cas d'un chargement souhaité en mode "online"

Fonctionnement :

1. L'application prend la liste des `bookIds` donnés en paramètre, et supprime tous les contenus liés à ces manuels.

#### Mettre à jour du contenu : `lls://commands/content-update`

Paramètres :
- `bookIds`  | _optional_ | Array\<Int> : liste des IDs des manuels à télécharger dans le cas d'un chargement souhaité en mode "online"
- `path` | _optional_ | String : lien vers un dossier contenant les ZIPs de contenu à traiter par l'application. Tous les schémas d'URLs sont à priori disponibles : `http(s)://`, `file://`, `sd://`. Les ZIPs doivent être nommés sous la forme `<ID_BOOK>.zip`, par exemple `28362233.zip`.


Fonctionnement :

1. Si aucun paramètre n'est renseignée, l'application va essayer de mettre à jour l'ensemble des manuels nécessitant une mise à jour de contenu.
2. Si le paramètre `bookIds` est renseigné, l'application va essayer de mettre à jour l'ensemble des manuels correspondant
3. Si le paramètre `path` est renseigné, l'application va récupérer les contenus `.zip` présents dans le dossier cible et mettre à jour les contenus correspondant dans l'application.

### Commandes relatives au "reset" de l'application

#### Remise à 0 de l'application : `lls://commands/reset`

Paramètres : _aucun paramètre_

Fonctionnement :

1. Supprime tous les contenus embarqués
2. Supprimer toutes les licences enregistrées
3. Supprimer tous les profils utilisateurs renseignés

### Commandes relatives aux accès internes à l'application

#### Ouvrir une ressource : `lls://commands/resource-open`

Paramètres :
- `bookId`  | _optional_ | \<Int> : ID du manuel à ouvrir
- `pageId`  | _optional_ | \<Int> : ID de la page à ouvrir
- `docId`  | _optional_ | \<Int> : ID du document à ouvrir

Fonctionnement :

1. Si aucun paramètre n'est fourni, l'application se contente de se lancer
2. Si `bookId` est renseigné, l'application s'ouvre sur le manuel correspondant
3. Si `pageId` est renseigné l'application s'ouvre sur la page correspondante
4. Si `docId` est renseigné, l'application accède au document `docId`

### Commandes relatives aux licences établissement

#### Activer une licence : `lls://commands/license-activate`

Paramètres :
- `code`  | _required_ | \<String> : Code licence de l'établissement

Fonctionnement :

1. Valide et ajoute la licence correspondant au `code` à l'application
2. Montre une erreur dans le cas où le `code` n'est pas valide

#### Désactiver une licence : `lls://commands/license-remove`

Paramètres :
- `code`  | _required_ | \<String> : Code de la licence à supprimer

Fonctionnement :

1. Supprimer la licence correspondant à `code` de l'application

### Commandes relatives aux utilisateurs

#### Connecter un utilisateur : `lls://commands/user-login`

Paramètres :
- `username`  | _required_ | \<String> : Nom d'utilisateur ou email de l'utilisateur
- `password`  | _required_ | \<String> : Nom d'utilisateur ou email de l'utilisateur
- `token`  | _optional_ | \<String> : Token JWT de l'utilisateur

Fonctionnement :

1. Si `token` est renseigné, essaye d'authentifier l'utilisateur par token
2. Si `username` ET `password` sont renseignés, essaye d'authentifier l'utilisateur par le couple `username` / `password`

#### Déconnecter un utilisateur : `lls://commands/user-logout`

Paramètres : _aucun paramètre_

Fonctionnement :

1. Déconnecte l'utilisateur courant