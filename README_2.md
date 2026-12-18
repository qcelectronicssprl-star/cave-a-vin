# Ma cave à vin

Application web personnelle de gestion de cave à vin.

- Chargez les photos d'étiquettes : l'IA (API Claude d'Anthropic) lit le domaine, l'appellation, le pays, la région, la couleur, le ou les cépages et le millésime.
- Notes d'appréciation trouvées sur internet : note moyenne Vivino, notes des critiques, période d'apogée, prix moyen, avec les liens vers les sources.
- Conseils d'accords mets-vins, dont des plats béninois et ouest-africains, avec la température de service et le carafage.
- Classement par provenance, cépage, millésime, couleur ou garde.
- Export Excel (.xlsx) : feuille « Cave » complète et synthèses par provenance, par cépage et par millésime.

## Utilisation

1. Ouvrez la page, par exemple avec GitHub Pages.
2. Dans « Réglages et sauvegarde », collez votre clé API Anthropic (à créer sur https://console.anthropic.com).
   La clé reste dans votre navigateur. Elle n'est jamais enregistrée dans ce dépôt et n'est envoyée qu'à api.anthropic.com.
3. Ajoutez vos étiquettes, validez, puis exportez en Excel.

## Données

La cave est enregistrée dans le navigateur (IndexedDB) de l'appareil utilisé.
Téléchargez régulièrement une sauvegarde (fichier .json) depuis « Réglages et sauvegarde ». Le même écran permet de la restaurer sur un autre appareil.

## Mise en ligne avec GitHub Pages

Settings → Pages → Source : « Deploy from a branch » → branche `main`, dossier `/ (root)`.
