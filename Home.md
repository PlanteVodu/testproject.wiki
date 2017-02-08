# Welcome to the FlashQuiz wiki!


## Documents Traitement des Votes et Statistiques (TVS)

1. [Liste des classes](wiki/%5BTVS%5D-Liste-des-classes)
2. [Architecture Session(s)](wiki/%5BTVS%5D-Architecture-sessions)
3. [Déroulement d'une session de vote](wiki/%5BTVS%5D-D%C3%A9roulement(s)-d'une-session-de-vote)

```
Terminal 1                                        | Terminal 2                        
--------------------------------------------------|---------------------------------------------------
$ make                                            | $ make 
Bonjour!                                          | Bonjour!
--------------------------------------------------|---------------------------------------------------
λ os                                              | λ
Demandé à démarrer un serveur sur le port 9090... |
Serveur démarré!                                  |
--------------------------------------------------|---------------------------------------------------
λ                                                 | λ js
                                                  | Demandé à rejoindre le serveur sur le port 9090...
                                                  | Reçu: Bienvenue #0!
--------------------------------------------------|---------------------------------------------------
λ                                                 | λ capitalize Une chaîne de caractères
                                                  | Reçu: UNE CHAÎNE DE CARACTÈRES
```