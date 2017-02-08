# Welcome to the FlashQuiz wiki!


## Documents Traitement des Votes et Statistiques (TVS)

1. [Liste des classes](wiki/%5BTVS%5D-Liste-des-classes)
2. [Architecture Session(s)](wiki/%5BTVS%5D-Architecture-sessions)
3. [Déroulement d'une session de vote](wiki/%5BTVS%5D-D%C3%A9roulement(s)-d'une-session-de-vote)

```
Terminal 1                        | Terminal 2                        
----------------------------------|-------------------------------------------
$ make                            | $ make
Bonjour!                          | Bonjour!
----------------------------------|-------------------------------------------
λ os                              | λ
Demandé à démarrer un serveur sur |
le port 9090...                   |
Serveur démarré!                  |
----------------------------------|-------------------------------------------
                                  | λ js
#0 nouvelle connexion établie     | Demandé à rejoindre le serveur sur 
λ                                 | le port 9090...
                                  | Reçu: Bienvenue #0!
----------------------------------|-------------------------------------------
λ                                 | λ capitalize Une chaîne de caractères
                                  | Reçu: UNE CHAÎNE DE CARACTÈRES
----------------------------------|-------------------------------------------
λ send-to-all Un message          | Reçu: Un message
----------------------------------|-------------------------------------------
#0 connexion terminée             | λ q
                                  | A la prochaine!
----------------------------------|-------------------------------------------
λ q                               | 
A la prochaine!                   |
```