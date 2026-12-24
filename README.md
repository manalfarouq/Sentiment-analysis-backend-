# zoroXP : backend d'analyse de sentiment

API qui indique si un commentaire est négatif, neutre ou positif, en six langues, pour les utilisateurs connectés.

Interface associée : [bureau rétro en Next.js](https://github.com/manalfarouq/Sentiment-analysis-frontend).

## Fonctionnement

L'API envoie le texte au modèle `nlptown/bert-base-multilingual-uncased-sentiment`, hébergé par Hugging Face, qui donne une note de 1 à 5 étoiles :

| Note | Réponse |
|---|---|
| 1 ou 2 | `Negative Feedback (1 or 2 stars)` |
| 3 | `Neutral Feedback (3 stars)` |
| 4 ou 5 | `Positive Feedback (4 or 5 stars)` |

Langues du modèle : français, anglais, espagnol, allemand, italien et néerlandais. Les comptes sont dans PostgreSQL, avec des mots de passe hachés par bcrypt.

## Démarrage

Il faut Docker et un jeton [Hugging Face](https://huggingface.co/settings/tokens).

```bash
git clone https://github.com/manalfarouq/Sentiment-analysis-backend-.git
cd Sentiment-analysis-backend-
cp .env.example .env        # renseigner le jeton, la clé JWT et la base
docker compose up --build
```

`DB_USER` doit valoir `sentiment_user`, l'utilisateur prévu dans `init.sql`. Documentation interactive : `http://localhost:8000/docs`.

## API

Le jeton se passe dans l'en-tête `token` et dure une heure.

| Route | Rôle |
|---|---|
| `POST /register/register` | créer un compte |
| `POST /auth/login` | obtenir un jeton |
| `POST /sentiment/predict` | analyser un texte (jeton requis) |
| `GET /data/test` | vérifier un jeton |

```bash
curl -X POST http://localhost:8000/sentiment/predict \
  -H "token: <jeton>" -H "Content-Type: application/json" \
  -d '{"text": "Service rapide et très agréable."}'
```

## Tests

Cinq tests couvrent l'inscription, la connexion, l'accès avec et sans jeton et l'analyse, avec une réponse simulée de Hugging Face. GitHub Actions les lance avec PostgreSQL à chaque push.

```bash
pip install pytest-mock
PYTHONPATH=. pytest -v
```

## Limites

- Le modèle est utilisé tel quel ; sa qualité n'a pas été mesurée sur un jeu annoté pour ce projet.
- Une panne de Hugging Face renvoie une erreur 500 sans explication.
- Toutes les origines CORS sont acceptées.
