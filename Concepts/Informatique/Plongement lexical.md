---
type: concept
tags: [year4]
aliases: [word embedding, word embeddings, Word2Vec, plongements lexicaux, vectorisation, embedding]
sources: ["[[Raw/Year 4/histoire du design et interactions /chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf|chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf]]"]
maj: 2026-12-04
---

**Définition (complément, hors du cours)** : représentation de chaque mot par un vecteur de quelques centaines de nombres, appris de façon que des mots employés dans des contextes semblables aient des vecteurs proches. Word2Vec (Tomas Mikolov et son équipe, [[Google]], 2013) a popularisé la méthode ; elle permet une « arithmétique » des mots (« roi » − « homme » + « femme » ≈ « reine »). Comme le modèle apprend les régularités des textes, il en apprend aussi les [[Stéréotype|stéréotypes]] : Bolukbasi *et al.* (2016) obtiennent « programmeur » − « homme » + « femme » ≈ « femme au foyer ».

## Dans le cours

- [[4 - Enjeux critiques de l'IA et du design]] : la vectorisation fait partie du traitement des données ; Word2Vec est cité comme exemple de modèle qui associe des rôles de genre à des professions ([[Biais algorithmique]]).
