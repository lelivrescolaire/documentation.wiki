# Workflow de commande automatique

1. [Récupération du catalogue produit](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-catalogue-produit)
2. [Commander pour une établissement](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#passage-dune-commande)
3. [Récupérer le statut de la commande](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-statut-dune-commande)
4. [Réaliser une commande complémentaire pour un établissement](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#r%C3%A9aliser-une-commande-compl%C3%A9mentaire-pour-un-%C3%A9tablissement)

## Environnements

Deux environnements sont à votre disposition pour la réalisation de vos appels: 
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
**Paramètres d'entrée : **
- `uai` : UAI du collège à l'origine de la commande
- `products` : Tableau des produits souhaités. Chaque produit est sous le format `{ <EAN_PRODUCT>: <QUANTITE_SOUHAITEE> }`

Exemple d'envoi : 
```
{
  "uai":"0010079F",
  "products": {"9791090910300":10}
}
```

**Retour d'appel**
* Code de réponse : `200`
* Contenu de la réponse : 
```
{
    "id": 5168623,
    "quantity": 10,
    "createdAt": 1525427704444,
    "school": "0010079F",
    "licenses": [
        {
            "id": 5168624,
            "createdAt": 1525427705147,
            "expiredAt": 1533106954000,
            "credits": 12,
            "code": "FY9AU75KJ",
            "creditsLeft": 12
        }
    ]
}
```

**Codes d'erreur**
* `401` : erreur d'authentification, probablement du à l'`apiKey`
* `400` : erreur dans le format des paramètres d'entrée. Autant que possible, un message décrivant l'erreur complètera le message.

## Récupération du statut d'une commande


APIs : 
* Via l'ID de la commande : `GET https://api(-dev).lelivrescolaire.fr/sales/commands/:commandId`. Renvoie une commande unique.

* Via l'UAI de l'établissement : `GET https://api(-dev).lelivrescolaire.fr/sales/schools/:UAI`. Renvoie la liste des commandes liées à l'établissement.

**Retour d'appel**

Code de réponse : `200`

Format d'une commande : 
```
{
    "id": 5168623,
    "quantity": 10,
    "createdAt": 1525427704444,
    "school": "0010079F",
    "licenses": [
        {
            "id": 5168624,
            "createdAt": 1525427705147,
            "expiredAt": 1533106954000,
            "credits": 12,
            "code": "FY9AU75KJ",
            "creditsLeft": 12
        }
    ]
}
```

## Réaliser une commande complémentaire pour un établissement

### OPTION 1: Je souhaite générer un nouveau code licence

Si vous souhaitez réaliser une nouvelle commande pour un établissement, il vous suffit de repasser par le [workflow de commande initial](https://github.com/lelivrescolaire/documentation/wiki/Commandes-&-Distribution#passage-dune-commande).

### OPTION 2: Je souhaite garder le même code licence

API : `PUT https://api(-dev).lelivrescolaire.fr/sales/commands/:commandId`

avec `commandId` le paramètre `id` renvoyé lors de la création de la commande

Les paramètres d'entrée et de sortie sont au format JSON.
**Paramètres d'entrée : **
- `products` : Tableau des produits souhaités. Chaque produit est sous le format `{ <EAN_PRODUCT>: <QUANTITE_SOUHAITEE> }`

Exemple d'envoi : 
```
{
  "products": {"9791090910300":20}
}
```

ce qui correspond à `20` exemplaires complémentaires du produit `9791090910300`.

**Retour d'appel**
* Code de réponse : `200`
* Contenu de la réponse : 
```
{
    "id": 5168623,
    "quantity": 10,
    "createdAt": 1525427704444,
    "school": "0010079F",
    "licenses": [
        {
            "id": 5168624,
            "createdAt": 1525427705147,
            "expiredAt": 1533106954000,
            "credits": 124,
            "code": "FY9AU75KJ",
            "creditsLeft": 124
        }
    ]
}
```