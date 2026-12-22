# Quizzy

Quiz live pour la classe, dans l'esprit de Kahoot : les élèves rejoignent avec un code ou un QR code, jouent en individuel ou en équipe, et suivent le classement en direct. Les questions viennent de « packs » que tu importes toi-même, une promotion après l'autre.

Application en un seul fichier HTML, sans compte élève, sans installation.

**Utiliser Quizzy : https://sxbconsulting.github.io/quizzy/**

## Comment ça marche

1. Ouvre Quizzy et choisis **J'anime la session**.
2. Importe un pack de questions (fichier `.json` ou texte collé). Règle le nombre de questions, les parties, le chrono et les points négatifs.
3. Projette le code de session ou le QR code. Les élèves saisissent leur prénom (et un nom d'équipe si besoin).
4. Quand tout le monde est connecté, clique sur **Lancer pour tous** : la partie démarre en même temps chez tous, avec les mêmes questions dans le même ordre.
5. Le classement individuel et par équipe se met à jour en direct. Le corrigé est consultable à la fin.

Un mode **Je m'entraîne seul** est aussi disponible.

## Fonctionnalités

- Code de session et QR code d'accès (le code est déjà rempli quand l'élève scanne)
- Départ synchronisé de la partie
- Classement en direct, individuel et par équipe (moyenne par joueur)
- Score : 100 points de base, bonus de rapidité (jusqu'à 50), bonus de série (jusqu'à 50), option −50 par mauvaise réponse
- Jokers 50/50 (2 par partie), titres et badges
- Réponses mélangées d'un élève à l'autre, mêmes questions pour tous
- Corrigé avec explication et source (page du cours)
- Plusieurs packs dans une bibliothèque locale

## Format d'un pack de questions

Un pack est un fichier JSON. **La première réponse de chaque question est la bonne** : Quizzy les mélange à l'affichage.

```json
{
  "titre": "Mon cours : chapitres 1 et 2",
  "parties": { "1": "Chapitre 1", "2": "Chapitre 2" },
  "questions": [
    {
      "p": 1,
      "q": "Quelle est la formule du taux de conversion ?",
      "o": ["Commandes ÷ sessions", "Commandes ÷ paniers", "Sessions ÷ commandes"],
      "e": "Part des visites qui finissent en achat.",
      "s": "p. 33"
    }
  ]
}
```

| Champ | Rôle |
|---|---|
| `titre` | Nom du pack |
| `parties` | Noms des parties (1 à 9) |
| `p` | Numéro de la partie de la question |
| `q` | Énoncé (300 caractères maximum) |
| `o` | 2 à 4 réponses, la bonne en premier |
| `e` | Explication affichée au corrigé (facultatif) |
| `s` | Source, par exemple la page du cours (facultatif) |

Limites : 200 questions par pack, environ 150 Ko.

## Confidentialité

- Aucune donnée n'est stockée en ligne : pas de base de données, pas de compte.
- Les packs restent dans le navigateur de l'animateur (stockage local). Les élèves les reçoivent au lancement de la session, par le canal temps réel, et ils disparaissent à la fermeture.
- Le temps réel passe par Supabase Realtime (diffusion uniquement). Chaque élève envoie son prénom, son équipe, son score et son avancement à l'animateur seul, qui rediffuse le classement à tous toutes les 2 secondes : la classe reste sous les quotas de l'offre gratuite (testé avec 26 joueurs).
- L'historique des sessions est enregistré uniquement dans le navigateur de l'animateur, avec export CSV.

## Limites connues

- Connexion internet nécessaire pour l'animateur et pour les élèves.
- Pas d'historique entre deux séances.
- Le corrigé n'est disponible qu'une fois le pack reçu par l'élève.

## Technique

HTML, CSS et JavaScript sans framework ni étape de build. Bibliothèques chargées par CDN : Supabase JS v2 et qrcode-generator. Hébergement : GitHub Pages.

- Promo ou classe : l'animateur indique la promo avant de lancer ; l'historique se filtre par promo et l'export CSV porte son nom.
- Reprise : un élève qui recharge sa page (ou dont le téléphone décroche) reprend sa partie là où il l'avait laissée, avec son score.
- L'écran reste allumé pendant la session, côté animateur et côté élève (si le navigateur le permet).
