# Imagerium — notes de radiologie (Obsidian + Quartz)

Ce dossier est à la fois ton coffre Obsidian (le dossier `content/`) et le dépôt GitHub qui publie le site.

## Contenu

- `content/` : les notes, un sous-dossier par spécialité (Cardio-Vasc, Interventionnel, Neuro, Onco-Dig, ORL, Ostéo, Ped, Séno, Thorax, Uro).
  - `index.md` de chaque dossier : courte description affichée sur la page du dossier.
  - `0 - Memo <spécialité>.md` : mémo vide à remplir.
  - 5 fiches déjà rédigées (Embolie pulmonaire, Pneumothorax, Fleischner 2017, AVC ischémique aigu, Bosniak 2019).
- `content/templates/` : modèles Obsidian (fiche pathologie, mémo, protocole, classification). Jamais publiés.
- `quartz.config.yaml` : réglages du site (titre, français, explorateur, adresses sans accents).
- `.github/workflows/deploy.yml` : publication automatique sur GitHub Pages à chaque envoi.

## Brouillons

Toute note qui contient `draft: true` en tête reste hors du site. C'est le cas de tous les mémos vides et des 5 fiches, à relire avant publication. Pour publier une note, supprime la ligne `draft: true`.

## Écrire dans Obsidian

1. Ouvre Obsidian → « Ouvrir un dossier comme coffre » → choisis `content/`.
2. Nouvelle note dans le bon dossier → commande « Modèles : insérer un modèle » → « Fiche pathologie ».
3. Relie les notes avec `[[Nom de la note]]` ; les liens deviennent cliquables sur le site.
4. Images : glisse-les dans la note (`![[image.png]]`). Uniquement des images anonymisées et dont tu as les droits.

## Mettre le site en ligne (gratuit, GitHub Pages)

1. Crée un compte GitHub, puis un dépôt nommé `imagerium`.
2. Envoie ce dossier dans le dépôt (GitHub Desktop est le plus simple).
3. Sur GitHub : Settings → Pages → Source : **GitHub Actions**.
4. Dans `quartz.config.yaml`, remplace `ton-pseudo` par ton nom d'utilisateur GitHub.
5. Chaque envoi republie le site à l'adresse `ton-pseudo.github.io/imagerium` en 1 à 2 minutes.

Pour l'automatiser depuis Obsidian, le module communautaire **Git** envoie tes modifications sans quitter l'application.

## Prévisualiser sur ton ordinateur (facultatif)

Nécessite Node.js 22.22 ou plus récent :

```
git clone https://github.com/jackyzha0/quartz.git
cd quartz && npm ci
# remplace le dossier content/ et quartz.config.yaml par les tiens
npx quartz build --serve
```

Puis ouvre http://localhost:8080.

## Documentation

- Quartz : https://quartz.jzhao.xyz
- Action GitHub de Quartz : https://quartz.jzhao.xyz/github-action
