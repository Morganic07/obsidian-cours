---
type: concept
tags: [year4]
aliases: [RAG, retrieval-augmented generation, génération augmentée de récupération, modèles de langage augmentés par récupération]
sources: ["[[Raw/Year 4/histoire du design et interactions /chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf|chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf]]"]
maj: 2026-12-04
---

**Définition** (d'après [[4 - Enjeux critiques de l'IA et du design]]) : architecture qui associe un modèle de langage à un mécanisme de récupération de documents (Lewis *et al.*, 2020) ; combinée à des [[Petit modèle de langage|petits modèles de langage]], elle unit puissance algorithmique et frugalité, permet une approche plus contextuelle, une meilleure maîtrise de la [[Propriété intellectuelle|propriété intellectuelle]] et une réduction des [[Hallucination (IA)|hallucinations]].

Fonctionnement : à chaque question, un moteur de recherche (souvent par similarité de [[Plongement lexical|plongements]]) sélectionne dans une base de documents les passages les plus pertinents, puis les transmet au modèle avec la question ; la réponse s'appuie sur ces sources, que l'on peut citer et mettre à jour sans réentraîner le modèle. [[Complément hors du cours|ⓘ]]

## Dans le cours

- [[4 - Enjeux critiques de l'IA et du design]] : une des alternatives frugales et décentralisées que l'autrice oppose aux grands modèles propriétaires.
