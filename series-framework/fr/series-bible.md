# Créer une bible de série IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Une bible de série est la référence commune de l’histoire, de la direction artistique et de la production. Elle précède la création des personnages récurrents et des plans. Un prompt décrit un clip ; la bible définit le monde que tous les clips respectent.

## Méthode
1. Fixer le concept, le public, le genre, le ton, le médium visuel, la durée et le format de diffusion.
2. Définir les règles du monde : époque, géographie, technologie, limites des événements extraordinaires et lieux récurrents.
3. Identifier le conflit central, la distribution, les relations et les intrigues ouvertes. Distinguer ce que le public sait de ce que chaque personnage sait.
4. Décrire le langage visuel : palette, matières, lumière, règles caméra, animation ou prise de vues réelle, politique audio.
5. Associer chaque fait validé à sa source et à sa révision. Les idées non approuvées restent des propositions. Tenir un état de travail séparé pour les épisodes en préparation.

## Modèle réutilisable
```yaml
series: "[titre]"
revision: "0.1"
status: proposed
premise: "[une phrase]"
audience: "[public]"
genre_and_tone: "[genre, registre émotionnel]"
world_rules: ["[règle]"]
visual_direction: "[médium, palette, lumière, matières]"
format: "[ratio master, ratio diffusion, durée]"
audio_policy: "[dialogues, ambiance, décision musique]"
cast: ["CH01", "CH02"]
locations: ["ENV01"]
open_threads: ["[question non résolue]"]
approved_sources: []
```

## Exemple — Lantern Lane
Exemple fictif original utilisé dans ce framework. Dans une ville côtière, Mina, apprentie réparatrice, et Jules, coursier, doivent remettre en état la lanterne d’un phare avant une tempête. Intérieurs ambre, lumière extérieure froide, animation 3D stylisée et ancrée dans le réel, silhouettes expressives, pas de musique de fond pendant les clips de dialogue. La pièce manquante de la lanterne est une intrigue ouverte, pas un fait résolu.

## Contrôle
- Un collaborateur peut-il résumer la série en une phrase ?
- Les règles permettent-elles de rejeter une proposition incompatible ?
- Chaque fait validé a-t-il une source ? Les questions ouvertes sont-elles consignées ?
- La bible distingue-t-elle un épisode prévu d’un épisode diffusé ?

Suite : [Design des personnages](character-design.md).
