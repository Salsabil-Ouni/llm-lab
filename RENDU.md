# Rendu : évaluation LLM sur AWS

**Salsabil Ouni** · dépôt `Salsabil-Ouni/llm-lab` · région `us-east-1` · instance `llm-lab` (`t3.large`)

Sommaire : [Étapes 1 à 5](#partie-obligatoire) · [Parties 1 à 7](#évaluation--registre-et-pipeline) · [Partie 8](#partie-8--personnaliser-linterface) · [Partie 9](#partie-9--questions-de-synthèse) · [Bonus A](#bonus-a--basculer-en-direct-entre-v1-et-v2) · [Bonus B](#bonus-b--preuve-du-fine-tuning)

## Partie obligatoire

### Étape 1 : repartir de zéro

Sortie des trois commandes de vérification : le numéro de compte, aucune pile `llm-lab`, aucun dépôt ECR.

![Vérification après nettoyage](rendu/captures/e1_verification.jpg)

### Étape 2 : Lab 4, CloudFormation

Sortie de `describe-stacks`, puis l'interface qui répond à une question.

![Sorties de la pile](rendu/captures/e2_sorties_pile.jpg)

![L'interface répond](rendu/captures/e2_reponse.png)

**Questions de synthèse**

1. **Pourquoi le modèle CloudFormation ne crée-t-il aucun rôle IAM ?** Le Learner Lab n'autorise pas la création de rôles. Le modèle réutilise le profil d'instance existant, `LabInstanceProfile`, qui donne à l'instance les droits nécessaires (ECR, Session Manager).
2. **Que cache `NoEcho`, et que ne cache-t-il pas ?** La valeur est masquée dans la console et les réponses de CloudFormation. Elle n'est pas chiffrée pour autant : le code d'accès est écrit en clair dans `/opt/llm/.env` sur l'instance, et passe aussi par le script de démarrage (`UserData`), lisible par quiconque a les droits sur l'instance.
3. **Deux avantages d'une pile ?** La reproductibilité : le même fichier recrée la même infrastructure, sans oubli, et il est versionné dans Git. La gestion d'ensemble : tout se met à jour ou se supprime en une seule opération, avec retour arrière automatique en cas d'échec.

**Question de la tâche 3 : à quoi sert la ligne `until docker compose exec -T ollama ollama list; do sleep 2; done` ?** Juste après `docker compose up`, Ollama n'est pas encore prêt à répondre. La boucle réessaie toutes les 2 secondes jusqu'à ce qu'il réponde, et seulement alors le script télécharge le modèle. Sans elle, le téléchargement pourrait échouer.

### Étape 3 : Lab 5, pipeline CI/CD

Historique de l'onglet Actions : exécution rouge de la tâche 4 (test en échec, `deploy` ignoré) et exécutions vertes.

![Historique des exécutions](rendu/captures/e3_historique.jpg)

![Exécution en échec](rendu/captures/e3_pipeline_rouge.jpg)

**Questions de synthèse**

1. **Intégration continue et déploiement continu ?** L'intégration continue est le job `test` : sur une machine GitHub, sans accès à AWS, il lance `pytest`. Le déploiement continu est le job `deploy`, exécuté seulement si les tests passent : image poussée dans ECR, application redémarrée sur l'instance, puis vérifiée.
2. **Pourquoi pas les identifiants AWS dans les secrets GitHub ?** Ceux du Learner Lab sont temporaires (il faudrait les recopier à chaque session) et donnent des droits larges hors d'AWS. L'exécuteur tourne sur l'instance et utilise son rôle : aucune clé à stocker.
3. **Sans la vérification de `/api/health` ?** `docker compose up -d` réussit dès que le conteneur est lancé, même s'il s'arrête juste après. Le pipeline serait vert alors que le service est en panne. La vérification fait échouer le job si la bonne version et le bon modèle ne répondent pas.

### Étape 4 : Lab 6, modèle affiné

En-tête « eps-assistant · modèle prêt » :

![En-tête avec eps-assistant](rendu/captures/e4_entete.png)

![Service sur eps-assistant](rendu/captures/e4_service_eps.jpg)

Les deux lignes de rappel de la tâche 5 : `llama3.2:3b` obtient 41,8 % (0/5), `eps-assistant` obtient 100 % (5/5).

![Rappel avant et après affinage](rendu/captures/e4_rappel.jpg)

**Tâche 6 : les limites du modèle affiné.** Trois questions posées à `eps-assistant`, sans RAG :

- internat : il affirme qu'un foyer et des appartements existent, alors qu'il devait dire qu'il ne sait pas. C'est une réponse inventée ;
- licence : il répond sur le Master 1, une question voisine ;
- dates des tranches : la réponse est correcte cette fois (31 décembre et 31 mars).

![Limites du modèle affiné](rendu/captures/e4_limites.png)

**Questions de synthèse**

1. **Pourquoi évaluer avec d'autres formulations ?** Pour vérifier que le modèle a appris les faits et les retrouve quand la question est posée autrement. Avec les phrases de l'entraînement, on mesurerait surtout la mémorisation, et le score serait trop optimiste.
2. **Pourquoi la même taille et la même vitesse ?** Les petites matrices LoRA sont fusionnées dans les poids du modèle de base. Le résultat a la même architecture, le même nombre de paramètres et la même quantification : seules les valeurs des poids changent.
3. **Où sont le modèle et son choix ?** Au Lab 6, le modèle est sur le disque de l'instance (dans Ollama) et le choix dans `/opt/llm/.env`, ni dans l'image ECR ni dans GitHub. Si la pile est recréée, les deux sont perdus. L'évaluation corrige cela : modèle dans S3, choix dans `deploy/modele.env`.
4. **Si les frais changent ?** Il faut mettre à jour les données, réentraîner, convertir et redéployer. La recherche documentaire (RAG) évite de réentraîner : elle fournit au modèle le texte à jour au moment de la question.

### Étape 5 : Lab 7, recherche documentaire (RAG)

**Lecture du code (tâche 1, `app/main.py`)**

- **Quelle opération mesure la proximité ?** La similarité cosinus. Les vecteurs sont ramenés à une longueur de 1 (`normaliser`), donc `rechercher` n'a besoin que d'un produit scalaire.
- **Où les passages sont-ils ajoutés ?** À la fin du prompt système, c'est-à-dire dans le premier message (`role: system`) envoyé au modèle, grâce à la fonction `consigne`.
- **Et si aucun passage ne dépasse le seuil ?** Rien n'est ajouté : le modèle répond avec ses connaissances générales et aucune ligne « Sources » ne s'affiche.

Réponses avec leur ligne « Sources » :

![Réponses avec sources](rendu/captures/e5_sources.png)

Les quatre rappels de la tâche 6 :

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` | 38,2 % (0/5) | 83,3 % (3/5) |
| `eps-assistant` | 100 % (5/5) | 100 % (5/5) |

![Les quatre rappels](rendu/captures/e5_quatre_rappels.jpg)

Réponse sur la session TEF après le commit de la tâche 7, sans réentraînement. La seconde question de la capture montre une limite : les passages retrouvés ne répondent pas à la question sur l'internat, et la réponse n'est pas fiable.

![Session TEF](rendu/captures/e5_session_tef.png)

**Questions de synthèse**

1. **Fine-tuning ou RAG quand les frais changent ?** Avec le fine-tuning, il faut réentraîner et redéployer. Avec le RAG, il suffit de modifier `app/connaissances.md` et de faire un commit. Seul le RAG peut citer ses sources.
2. **Le seuil de 0,45 ?** Il écarte les passages trop éloignés de la question. Dans nos essais, les bons passages obtenaient environ 0,63 à 0,82, et la question sur le cloud au plus 0,34. Avec 0, les trois passages les plus proches seraient ajoutés à toute question, même hors sujet. Avec 0,9, presque aucun ne passerait : le RAG serait désactivé en pratique.
3. **« Et pour un étudiant étranger ? »** La recherche ne porte que sur cette dernière question, qui ne parle ni de coût ni de cycle ingénieur : elle risque de manquer les passages sur les frais. On peut chercher avec les deux dernières questions réunies, ou faire reformuler une question complète avant la recherche.
4. **Pourquoi la consigne ne suffit-elle pas ?** C'est une demande, pas une garantie : le modèle peut compléter avec une réponse plausible mais inventée. Ici, deux passages faiblement liés dépassaient le seuil (0,51 et 0,47) et le modèle a brodé sur un « foyer ». On peut relever le seuil, ajouter l'information exacte aux connaissances et vérifier les réponses.

## Évaluation : registre et pipeline

### Partie 1 : registre de modèles dans S3

Sortie de `get-bucket-versioning` :

![Versionnage activé](rendu/captures/p1_versionnage.jpg)

### Partie 2 : publier v1

![v1 dans le registre](rendu/captures/p2_registre.jpg)

### Partie 3 : décrire le modèle

Le fichier [`deploy/modele.env`](deploy/modele.env) décrit le modèle en service.

### Partie 4 : le script de déploiement

1. **Pourquoi rien n'est téléchargé si le modèle est déjà dans Ollama ?** Le script cherche d'abord `NOM:VERSION` dans `ollama list`. S'il y est, il passe directement à la bascule. Un retour vers une version déjà déployée est donc rapide : pas de nouveau téléchargement de 2 Go.
2. **Et si `MODEL_SHA256` ne correspond pas ?** Le fichier téléchargé est supprimé, le script s'arrête avec une erreur et le job de déploiement échoue. Le `.env` n'est pas modifié, car cette étape vient après la vérification : l'ancien modèle reste en service.
3. **Pourquoi `eps-assistant:v1` et non `eps-assistant` ?** Plusieurs versions peuvent coexister dans Ollama. L'en-tête et `/api/health` indiquent la version réellement servie, et l'on revient à une version précédente en changeant seulement ce nom.

### Partie 5 : le script dans le pipeline

L'étape « Déployer le modèle » dépliée, puis l'en-tête de l'interface.

![Déployer le modèle, début](rendu/captures/p5_deployer_debut.jpg)

![Déployer le modèle, fin](rendu/captures/p5_deployer_fin.jpg)

![En-tête avec v1](rendu/captures/p5_entete_v1.png)

### Partie 6 : la version v2

**Voie A** : mon propre modèle, `assistant-tp53`, un assistant sur le gène TP53 affiné dans Colab. Sur les questions de test, le rappel passe de 44,0 % avant l'entraînement (1/10 à plus de 80 %) à 98,2 % après (10/10).

![Les deux versions dans le registre](rendu/captures/p6_deux_versions.jpg)

### Partie 7 : déployer v2, revenir à v1

Premier déploiement de v2 (téléchargement, vérification `OK`, création) :

![Déploiement de v2](rendu/captures/p7_pipeline_v2.jpg)

Retour à v1, sans téléchargement :

![Retour à v1](rendu/captures/p7_retour_v1.jpg)

L'interface avec v2 :

![Interface avec v2](rendu/captures/p7_interface_v2.png)

## Partie 8 : personnaliser l'interface

Modifications : couleur violette, bandeau avec sous-titre, bulles arrondies, message d'accueil, titre de l'onglet « Assistant de Salsabil pour le gène TP53 ». Modification personnelle : un pied de page avec mon nom et celui de l'assistant.

Avant :

![Avant](rendu/captures/p8_avant.png)

Après :

![Après](rendu/captures/p8_apres.png)

Journal du test en échec (tâche 8.5) : le test cherchait encore « LLM Lab ».

![Test en échec](rendu/captures/p8_test_en_echec.jpg)

## Partie 9 : questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**

Le fichier pèse environ 2 Go. Git est fait pour du texte, garde tout l'historique, et GitHub refuse les fichiers de plus de 100 Mo. Le modèle est donc dans le registre S3. Le dépôt ne contient que sa description, `deploy/modele.env` : nom, version, emplacement S3, empreinte SHA-256 et consigne système.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**

Elle prouve que le fichier téléchargé est exactement celui qui a été validé : ni corrompu, ni remplacé. Si le fichier est remplacé dans S3, tout dépend de l'instance. Si `NOM:VERSION` existe déjà dans Ollama, rien n'est téléchargé et l'ancien modèle reste en service. Sinon (par exemple sur une instance neuve), le fichier est téléchargé, l'empreinte ne correspond pas, le fichier est supprimé, le déploiement échoue et le `.env` n'est pas modifié.

**3. Pourquoi générer une URL d'envoi plutôt que coller des identifiants AWS dans Colab ?**

Colab est un environnement extérieur à AWS, et un notebook se partage facilement. Des identifiants collés dedans donneraient accès à tout le compte. L'URL présignée n'autorise qu'une seule opération (déposer un fichier), à un seul emplacement, pendant une heure.

**4. Le chemin S3 contient déjà la version. À quoi sert alors le versionnage du bucket ?**

La version dans le chemin nomme les livraisons (`v1`, `v2`). Le versionnage du bucket protège contre les erreurs : si un fichier est écrasé ou supprimé sous la même clé, l'ancienne version de l'objet reste récupérable, avec sa date de dépôt.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir avec 20 versions successives ?**

v1 était déjà dans Ollama : aucun téléchargement ni création, seul le conteneur de l'application redémarre. Avec 20 versions d'environ 2 Go chacune, le disque de l'instance se remplirait. Il faudrait une règle de conservation : garder la version en service et la précédente, supprimer les autres avec `ollama rm`, nettoyer les anciennes images (`docker image prune`), et ajouter des règles de cycle de vie dans ECR et S3. Le registre S3 reste l'archive d'où l'on peut tout retélécharger.

## Bonus A : basculer en direct entre v1 et v2

La même question, signée v1 puis v2. v1 est le modèle de l'école : il répond à côté sur TP53, ce qui est attendu.

![Réponse signée v1](rendu/captures/bonusA_reponse_v1.png)

![Réponse signée v2](rendu/captures/bonusA_reponse_v2.png)

**Quel modèle était en service après le dernier commit, et pourquoi ?**

Pour que le test soit parlant, j'ai d'abord rebasculé en direct sur v1, puis fait un commit (`ddfca0f`, ajout du dossier `rendu`) sans toucher à `deploy/modele.env`.

![En direct sur v1 avant le commit](rendu/captures/bonusA_avant_commit_v1.jpg)

Après le pipeline, `/api/health` répond :

```json
{"ok":true,"version":"ddfca0f","modele":"assistant-tp53:v2","modele_pret":true,"rag":true,"embedding":"bge-m3","embedding_pret":true,"passages":0}
```

C'est **v2** (`passages` vaut 0 car l'index du RAG était encore en cours de calcul). Le pipeline relit `deploy/modele.env`, qui décrit v2, et remet l'instance dans l'état écrit dans le dépôt. La bascule directe est donc temporaire.

**Pourquoi préfère-t-on la bascule par commit en production ?** Le dépôt reste la seule description de ce qui tourne. Chaque changement est daté, signé, testé et vérifié (empreinte, santé du service), et l'on revient en arrière en rejouant une exécution. Une bascule à la main ne laisse pas de trace dans Git et disparaît au déploiement suivant.

## Bonus B : preuve du fine-tuning

Notebook exécuté : [`rendu/fine_tuning_tp53.ipynb`](rendu/fine_tuning_tp53.ipynb) (`SOURCE = "perso"`, liste `MES_FAITS`, six époques, rappels avant et après, envoi vers S3).

Empreinte de ma v2 :

```
MODEL_SHA256=d1229bd6db58b4ca6f955eacfde907358b68ea37f1826fd4d42075e9c2a1486e
```

Date de dépôt dans S3 :

![Date de dépôt](rendu/captures/bonusB_date_depot_s3.jpg)

Le pipeline a vérifié cette empreinte sur le fichier de mon registre (`: OK`) :

![Vérification par le pipeline](rendu/captures/p7_pipeline_v2.jpg)

L'interface répond sur mon sujet, avec `assistant-tp53:v2` dans l'en-tête :

![Interface TP53](rendu/captures/p7_interface_v2.png)

## Complément : performance

Mesure faite sur l'instance `llm-lab` (`t3.large` : 2 processeurs virtuels, 8 Go de mémoire, sans carte graphique), avec `ollama run --verbose assistant-tp53:v2` et la question « Que signifie R175H ? ». C'est une seule mesure : elle donne des ordres de grandeur.

| Mesure | Temps |
| --- | --- |
| Chargement du modèle en mémoire | 11,6 s |
| Génération de la réponse (24 jetons, 3,2 jetons par seconde) | 7,5 s |
| La même question dans l'interface web | 28 à 45 s |

La génération n'explique qu'une partie de l'attente. Le chargement en explique une autre : Ollama décharge le modèle après quelques minutes sans question. Le reste vient probablement de la recherche documentaire et de la lecture de la consigne, que je n'ai pas mesurées séparément.

Pistes d'amélioration, non appliquées :

1. **Garder le modèle en mémoire** (`OLLAMA_KEEP_ALIVE`) : évite environ 12 s après une pause. Il faut modifier `docker-compose.yml`, et la mémoire reste occupée en permanence.
2. **Adapter la recherche documentaire** : les documents indexés parlent de l'école, pas de TP53. On pourrait la désactiver pour `assistant-tp53`, ou mieux, indexer des documents sur TP53, ce qui permettrait aussi de citer des sources. Gain de temps non mesuré.
3. **Choisir une instance plus rapide** (par exemple `m7i`, essayée à l'étape 2) : réponses plus rapides attendues, pour un coût plus élevé. Vitesse non mesurée.
