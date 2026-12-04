---
type: concept
tags: [year4]
aliases: [GAN, GANs, generative adversarial network, generative adversarial networks, réseaux antagonistes génératifs, réseau adverse génératif]
sources: ["[[Raw/Year 4/histoire du design et interactions /chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf|chp4 - Frédérique krupa - enjeux critiques de l'IA et du design le progrès sans fin (1).pdf]]"]
maj: 2026-12-04
---

**Définition** (d'après [[4 - Enjeux critiques de l'IA et du design]]) : modèles introduits en 2014 (Goodfellow *et al.*) qui ont marqué une rupture dans la génération d'images ; conçus d'abord pour produire des [[Données synthétiques|données synthétiques]] destinées à entraîner d'autres modèles, ils sont associés par le texte aux outils qui génèrent des images photoréalistes à partir de requêtes textuelles.

Fonctionnement : deux [[Réseau de neurones|réseaux de neurones]] s'affrontent. Le **générateur** fabrique des images à partir de bruit aléatoire ; le **discriminateur** apprend à distinguer les vraies images des fausses. Chacun s'améliore en cherchant à battre l'autre, jusqu'à ce que les faux soient indiscernables : c'est la technique des premiers [[Deepfake|deepfakes]] et du site « This Person Does Not Exist » (StyleGAN, 2019). Les outils texte-image actuels ([[DALL-E]] 2 et 3, [[Midjourney]], Stable Diffusion) reposent surtout sur des [[Modèle de diffusion|modèles de diffusion]], qui ont supplanté les GANs vers 2021-2022. [[Complément hors du cours|ⓘ]]

## Dans le cours

- [[4 - Enjeux critiques de l'IA et du design]] : les GANs « matérialisent des choix idéologiques » sur ce qu'est une image légitime et une esthétique valorisée ; ils s'imposent dans les logiciels de design sans que les designers aient été associés à leur conception.
