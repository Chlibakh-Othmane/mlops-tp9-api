# TP09 - Bilan

Machine : Windows 11, 16 coeurs logiques, Python 3.12, scikit-learn 1.9.1.
Probabilite de Mme Benali : 0.8899 partout (API, tests, version securisee, conteneur).
Mesures faites sur http://127.0.0.1 : sous Windows, "localhost" est d'abord resolu en IPv6 (::1)
alors qu'uvicorn n'ecoute que sur 127.0.0.1, ce qui ajoute environ 2 s a chaque nouvelle connexion.

## Mesures (etapes 6 et 7)
| Mesure                          | req/s | mediane    | p95        |
|---------------------------------|-------|------------|------------|
| Modele charge une seule fois    | 22    | 46.6 ms    | 67.7 ms    |
| Modele recharge a chaque appel  | 7     | 143.8 ms   | 184.8 ms   |
| 1 processus, 20 clients         | 19    | 1048.0 ms  | 1274.1 ms  |
| 2 processus, 20 clients         | 29    | 680.5 ms   | 1083.6 ms  |

Rapport des medianes (etape 6) : 143.8 / 46.6 = environ 3,1 fois plus lent.
Gain de --workers 2 (etape 7) : 19 -> 29 req/s (x 1,5), mediane 1048 -> 680 ms.

## Securite (etapes 9 a 16)
| Pratique             | Attaque            | Brouillon                                   | Version securisee                              |
|----------------------|--------------------|---------------------------------------------|------------------------------------------------|
| 1 HTTPS              | espion             | cle "admin" et dossier lus en clair         | octets chiffres (TLS), illisibles              |
| 2 Cle d'API          | dictionnaire       | cle trouvee en 11 essais ('admin')          | 14 essais -> 401, echec                        |
| 3 Secrets            | docker history     | cle en dur (code et ENV du Dockerfile)      | aucune cle dans le code ni dans l'image        |
| 4 Validation         | entrees piegees    | 3 x 200 absurdes + 3 x 500                  | 6 x 422 avant d'appeler le modele              |
| 5 Limite de debit    | 100 requetes       | 100 x 200                                   | 54 x 200 puis 46 x 429                         |
| 6 Erreurs discretes  | montant = abc      | 500 + trace de 5633 car. (chemin, libs)     | 422 de 151 car. ; brouillon corrige : 21 car.  |
| 7 Sans privileges    | touch dans models/ | root : modele_pirate.pkl cree               | utilisateur app : Permission denied            |
| 8 Journal            | lecture des logs   | cle=admin et donnees du client au journal   | id, version, proba, duree ; 401/422/429 visibles |
