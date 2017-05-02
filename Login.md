# Documentation API 

## URL 

L'API se trouve à l'URL suivante :
   * http://79.137.74.0:3000 

## Spécification des requêtes

Les requêtes authentifiées doivent être composées des headers suivants :
`Content-Type:application/x-www-form-urlencoded
 Authorization:Bearer **TOKEN USER**`

Une requête authentifiée avec les mauvais identifiants retourne l'erreur suivante :
```json { "errors": "Not Authenticated" }```

## Routes

### Connexion 

| Auth | Method | URL |
| ------ | ------ | ------ |
| Non | Post | /login |

La méthode doit recevoir un objet json de la sorte :
```json
 {
    "email": "ynov@ynov.com",
    "password": "azerty"
  }```

Résultat

```json
results: {
  "errors": false,
  "auth_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxMH0._TyjRfHP-5l-13o0edRNwc5Or0Q9Iov53wJMI0mEzps",
  "user": {
    "id": 10,
    "email": "benjamin.thomas7@ynov.com",
    "firstname": benjamin,
    "lastname": thomas,
    "adress": {
      "postal": 69007,
      "adress": "avenue du test",
      "ville": "Lyon"
    },
    "game": {
      "xp": 0,
      "points": 0
    },
    "description": "j'aime les pates"
  }
}```

