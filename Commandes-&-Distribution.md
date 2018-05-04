# Workflow de commande automatique

1. [Récupération du catalogue produit](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-catalogue-produit)
2. [Commander pour une établissement](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#passage-dune-commande)
3. [Récupérer le statut de la commande](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9cup%C3%A9ration-du-statut-dune-commande)
4. [Réaliser une commande complémentaire](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#r%C3%A9aliser-une-commande-compl%C3%A9mentaire)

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
  id: 12345,
  reference: "Français 5e 2016",
  price: 499,
}
```

Exemple de produit de type pack : 
```
{
  id: 4567,
  reference: "Pack 5e",
  price: 1999,
}
```

## Passage d'une commande

API : `POST https://api(-dev).lelivrescolaire.fr/sales/commands`

Les paramètres d'entrée et de sortie sont au format JSON.
**Paramètres d'entrée : **
- `uai` : UAI du collège à l'origine de la commande
- `products` : Tableau des produits souhaités. Chaque produit est sous le format `{ id: <ID_PRODUCT>, quantity: <QUANTITE_SOUHAITEE> }`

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
            "creditsLeft": 12,
            "order": 5168623,
            "devices": [],
            "books": [
                1374088,
                1374085,
                1374082,
                1335887
            ]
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

Format d'une commande : `{ id: 123, license: "ABCD", "uai": "007ECDT" }`. 
* `id` correspond à l'identifiant unique de votre commande, et est à conserver pour obtenir son statut. 
* `license` contient le code licence permettant l'accès aux manuels numériques commandés.
* `uai` correspond à l'UAI de l'établissement scolaire lié à la commande

## Réaliser une commande complémentaire

Si vous souhaitez réaliser un complément de commande pour un établissement, il vous suffit de repasser par le [workflow de commande initial](https://github.com/lelivrescolaire/lelivrescolaire.fr/wiki/Commandes-&-Distribution#passage-dune-commande).