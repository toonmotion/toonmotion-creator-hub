# Écrire des épisodes pour une série IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Écrire d’abord pour l’histoire, puis diviser le scénario en générations réalisables. Un clip ne correspond pas automatiquement à une scène entière ; une scène ne correspond pas automatiquement à un épisode.

## Méthode
1. Définir la question de l’épisode, la situation initiale, l’escalade, le tournant et la fin.
2. Donner à chaque scène un objectif : révélation, évolution de relation, obstacle ou résolution. Supprimer les répétitions sans fonction.
3. Attribuer IDs de scène, participants, lieu, temps du récit, durée estimée et actions. Rédiger les dialogues exacts avec les locuteurs.
4. Comparer la continuité à la bible validée : connaissances, chronologie, relations, tenues et objets. Flashbacks et actions parallèles suivent des branches distinctes.
5. Découper en clips selon les véritables contraintes de durée, références et audio du moteur. Garder l’histoire intacte ; répartir aux coupes motivées plutôt que précipiter les dialogues.
6. Prévoir réactions, déplacements et respiration. Lire les dialogues à voix haute ou minuter une voix témoin avant de fixer la durée.

## Extrait d’épisode de 30 secondes (illustratif)
| Scène | Temps | Action dramatique | Changement d’état |
|---|---|---|---|
| EP01-S01 | 0–10 s | Mina inspecte la lanterne ; Jules arrive | apprend qu’une pièce manque |
| EP01-S02 | 10–20 s | Jules découvre une clé sur l’établi | clé transférée à Jules |
| EP01-S03 | 20–30 s | ils regardent la tempête | décident de partir ; quête ouverte |

## Fiche scène
```yaml
scene: EP01-S01
track: MAIN
story_time: "[temps relatif]"
purpose: "[ce qui change]"
cast: ["CH01","CH02"]
location: ENV01
state_in: "[faits connus]"
action: "[actions visibles]"
dialogue: ["CH02: Tu as trouvé la pièce ?"]
state_out: "[faits modifiés]"
duration_target_s: 10
```

## Contrôle
Chaque action est-elle filmable ? Chaque locuteur sait-il ce que suppose sa réplique ? Une intrigue ouverte est-elle résolue accidentellement ? Compter la durée réelle prévue, pas la longueur du prompt. Garder les modifications à l’état de travail jusqu’à validation explicite.

Suite : [Framework multishot](multishot-framework.md).
