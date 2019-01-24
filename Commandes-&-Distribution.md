# Workflow de commande automatique

1. [Récupération du catalogue produit](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-catalogue-produit)
2. [Commander pour une établissement](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#passage-dune-commande)
3. [Récupérer le statut de la commande](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-statut-dune-commande)
4. [Réaliser une commande complémentaire pour un établissement](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9aliser-une-commande-compl%C3%A9mentaire-pour-un-%C3%A9tablissement)
5. [Créer les référents pour un ou plusieurs établissement(s)](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#cr%C3%A9er-les-r%C3%A9f%C3%A9rents-pour-un-ou-plusieurs-%C3%A9tablissements)

## Environnements

Deux environnements sont à votre disposition pour la réalisation de vos appels :
- **Pré-production** : `https://api-dev.lelivrescolaire.fr`. Disponible pour vos tests, les codes licences générées ne seront pas valables sur des applications de production.
- **Production** : `https://api.lelivrescolaire.fr`. Environnement principal, une commande engage le distributeur qui la passe et entraîne la réalisation d'une facture adressée dans les semaines suivant la commande.

## Authentification

L'ensemble des appels sur ces APIs est conditionné à l'envoi d'une clé distributeur identifiant l'entreprise source. **Il est de votre responsabilité de conserver cet identifiant de manière confidentielle et sécurisée.**

La clé distributeur est envoyée via un "paramètre de query" `apiKey`. Un appel sur l'URL `https://api.lelivrescolaire.fr/webservice` devient donc `https://api.lelivrescolaire.fr/webservice?apiKey=ABC` avec ici `ABC` la clé distributeur.

## Récupération du catalogue produit

API : `GET https://api(-dev).lelivrescolaire.fr/sales/products`

Format de sortie : JSON
Exemple de produit de type manuel numérique :
```
{
  id: "01t0Y000001BBJOQA4",
  reference: "Numerique_2017-Français 5e - Manuel numérique interactif",
  price: 4,
  ean: "9791090910270"
}
```

Exemple de produit de type pack :
```
{
  id: "01t0Y000001rBbtQAE",
  reference: "Numerique_2017-Pack numérique 5e toutes matières",
  price: 19,
  ean: "9791090910386"
}
```

## Passage d'une commande

API : `POST https://api(-dev).lelivrescolaire.fr/sales/commands`

Les paramètres d'entrée et de sortie sont au format JSON.

**Paramètres d'entrée :**
- `uai` : UAI du collège à l'origine de la commande
- `products` : Tableau des produits souhaités. Chaque produit est sous le format `{ <EAN_PRODUCT>: <QUANTITE_SOUHAITEE> }`
- `price` (optionnel) : permet de vérifier que le valeur envoyée est bien égale au prix de la commande générée
- `vref` (optionnel) : permet de spécifier la référence de votre facture

Exemple d'envoi :
```
{
  "uai":"0010079F",
  "products": {"9791090910300":10},
  "price": 150,
  "vref": "361715"
}
```

**Retour d'appel**
* Code de réponse : `200`
* Contenu de la réponse :
```
{
    "school": "0941091A",
    "code": "Y5WWH7O",
    "credits": 378,
    "vref": "361715",
    "createdAt": "2018-07-05T05:26:31.224Z",
    "expiredAt": "2019-08-01T16:41:21.000Z"
}
```

**Détail**
* `school` : UAI de l'établissement concerné
* `code` : code licence à utiliser pour l'activation des applications
* `credits` : estimation du nombre d'appareils autorisés. Cette information est surtout utile pour constater la prise en compte d'une mise à jour de commande.
* `createdAt` : date de création de la licence au format ISO 8601
* `expiredAt` : date d'expiration de la licence au format ISO 8601

**Codes d'erreur**
* `401` : erreur d'authentification, probablement du à l'`apiKey`
* `400` : erreur dans le format des paramètres d'entrée. Autant que possible, un message décrivant l'erreur complètera le message.
* `409` : conflit entre le prix envoyé et le prix de la commande qui a été générée.

## Récupération du statut d'une commande


APIs :
* Via le code de la licence : `GET https://api(-dev).lelivrescolaire.fr/sales/commands/:code`. Renvoie une licence unique.


**Retour d'appel**

Code de réponse : `200`

Format d'une commande :
```
{
    "vref": "BC EMLS177442",
    "school": "0941091A",
    "code": "Y5WWH7O",
    "credits": 378,
    "booksNumber": 1,
    "createdAt": "2018-07-05T05:26:31.224Z",
    "expiredAt": "2019-08-01T16:41:21.000Z",
    "products": [{
      "ean": "9791090910225",
      "books": [
          "Histoire-Géographie-EMC 6e"
      ],
      "quantity": 378
    }]
}
```

## Réaliser une commande complémentaire pour un établissement

### OPTION 1: Je souhaite générer un nouveau code licence

Si vous souhaitez réaliser une nouvelle commande pour un établissement, il vous suffit de repasser par le [workflow de commande initial](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#passage-dune-commande).

### OPTION 2: Je souhaite garder le même code licence

API : `PUT https://api(-dev).lelivrescolaire.fr/sales/commands/:code`

avec `code` le paramètre `code` renvoyé lors de la création de la commande

Les paramètres d'entrée et de sortie sont au format JSON.

**Paramètres d'entrée :**
- `products` : Tableau des produits souhaités. Chaque produit est sous le format `{ <EAN_PRODUCT>: <QUANTITE_SOUHAITEE> }`
- `price` (optionnel) : permet de vérifier que le valeur envoyée est bien égale au prix de la commande générée
- `vref` (optionnel) : permet de spécifier la référence de votre facture

Exemple d'envoi :
```
{
  "products": {"9791090910300":20},
  "price": 150
  "vref": "1896155"
}
```

ce qui correspond à `20` exemplaires complémentaires du produit `9791090910300`.

**Retour d'appel**
* Code de réponse : `200`
* Contenu de la réponse :
```
{
    "school": "0941091A",
    "code": "Y5WWH7O",
    "credits": 403,
    "vref": "1896155"
    "createdAt": "2018-07-05T05:26:31.224Z",
    "expiredAt": "2019-08-01T16:41:21.000Z"
}
```

**Codes d'erreur**
* `401` : erreur d'authentification, probablement du à l'`apiKey`
* `400` : erreur dans le format des paramètres d'entrée. Autant que possible, un message décrivant l'erreur complètera le message.
* `409` : conflit entre le prix envoyé et le prix de la commande qui a été générée.

## Créer les référents pour un ou plusieurs établissement(s)

API : `POST https://api(-dev).lelivrescolaire.fr/sales/referents`

Les paramètres d'entrée et de sortie sont au format JSON.

**Paramètres d'entrée :**

Tableau d'objets contenant chacun :
- `email` : l'email du référent
- `uai` : l'uai de l'école associée au référent

Exemple d'envoi :
```
[{
  "email": "my.email@gmail.com",
  "uai": "0011275F"
}]
```

**Retour d'appel**
* Code de réponse : `200`
* Contenu de la réponse :
```
[{
  "id": 5746352,
  "profileId": 5746352,
  "email": "my.email@gmail.com",
  "emailCanonical": "test@testtytt",
  "created": 1536219837185,
  "updated": 1536222114061,
  "passwordUpdateRequired": false,
  "enabled": true,
  "confirmed": true,
  "role": "ROLE_REFERENT",
  "roleCalc": "ROLE_USER",
  "isStudent": false,
  "isTeacher": true,
  "academicEnabled": true,
  "hasTrialData": false,
  "isTrialData": false,
  "schools": [
      884456
  ],
  "classes": [],
  "subjects": [],
  "levels": [],
  "revisions": [],
  "hasRenewedSubscription": false
}]
```

**Codes d'erreur**
* `401` : erreur d'authentification, probablement du à l'`apiKey`
* `400` : erreur dans le format des paramètres d'entrée. Autant que possible, un message décrivant l'erreur complètera le message.
