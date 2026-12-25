# Mot à mot

Jeu d'échelle de mots en français : change une lettre à la fois pour atteindre le mot final. Seul, contre l'ordi, ou de 2 à 6 joueurs, sur le même téléphone ou en ligne.

- `index.html` : le jeu (page, style, code)
- `mots.js` : le dictionnaire de 4, 5 et 6 lettres
- `supabase.js` : bibliothèque supabase-js 2.120.0 (licence MIT), pour les parties en ligne
- `lilita.woff2` : police Lilita One (licence OFL)

Les parties en ligne passent par Supabase Realtime en diffusion : aucune table, rien n'est enregistré. Liste de mots tirée de `an-array-of-french-words`.
