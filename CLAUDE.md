# Contexte
Portfolio public d'un développeur Java expérimenté en reconversion vers AI Engineer.
Objectif : apprendre en profondeur et pouvoir défendre chaque projet en entretien.

# Conventions
- Python 3.12, dépendances gérées avec uv (`uv add`, jamais pip directement)
- Annotations de type sur toutes les fonctions
- Documentation, commentaires et notebooks en français
- Notebooks exécutables de haut en bas, sans erreur
- Messages de commit au format Conventional Commits (feat:, fix:, docs:, chore:)
- Code vérifié et formaté avec Ruff (`uv run ruff check . --fix` puis `uv run ruff format .`) avant chaque commit

# Sécurité (dépôt public)
- Jamais de clé d'API, de mot de passe ni de donnée réelle dans le code ou les notebooks
- Les secrets passent par `.env` (ignoré par git) ; `.env.example` liste les variables
- Les données restent dans `data/` (ignoré par git)

# Pédagogie
- Expliquer le code produit et les choix techniques, en faisant le lien avec Java quand c'est utile
- Proposer d'abord une approche simple, puis les améliorations possibles
- Ne pas écrire à ma place les exercices que je fais pour apprendre : guider plutôt que livrer