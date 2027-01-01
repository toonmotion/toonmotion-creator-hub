# Choisir un moteur de génération vidéo IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Choisir le moteur selon les besoins de la scène, pas un classement universel. Noms, fonctionnalités, prix et accès évoluent ; une fonctionnalité du site fournisseur n’est pas forcément disponible dans chaque API ou plateforme.

## Tableau de décision
| Besoin | Workflow recommandé si pris en charge |
|---|---|
| Plusieurs personnages récurrents et décor précis | Références multiples image/assets |
| Composition initiale fidèle | Image vers vidéo avec image narrative de départ |
| Composition finale précise | Images de départ et d’arrivée compatibles pour un plan continu |
| Pas d’identité préétablie | Texte vers vidéo |
| Plusieurs coupes dans un clip | Multishot natif, sinon clips séparés |
| Dialogue parlé | Audio natif vérifié, sinon postproduction |
| Action complexe ou longue | Clips courts assemblés au montage |

## Vérifier avant de dépenser
Consigner modèle et variante exacts, plateforme/API, date de vérification, mode, types et nombre de références acceptés, durée/résolution/ratio, audio, prix affiché au membre et droits/limites. Vérifier l’intégration réelle plutôt qu’une annonce commerciale. HappyWan, Kling, Seedance, Veo, Vidu et d’autres familles sont des candidats ; ce guide ne promet volontairement aucune capacité ou aucun tarif actuel.

## Protocole de test
Utiliser la même scène validée, les mêmes références, durée et résolution quand comparables. Documenter les adaptations nécessaires. Fixer les critères en amont : identité, continuité spatiale, jeu, caméra, dialogue, défauts, délai et coût total. Consigner toutes les tentatives, y compris les échecs ; ne pas comparer uniquement les meilleurs résultats sans le préciser.

```yaml
test_id: "[ID]"
engine_variant: "[exact]"
mode: "[mode]"
verification_source: "[documentation ou interface observée]"
verified_on: "[date]"
reference_manifest: "[fichier]"
settings: "[durée, ratio, résolution, audio]"
estimated_cost: "[devise ou crédits]"
observed_result: "[non testé tant que non exécuté]"
decision: "[accepter/refuser et pourquoi]"
```

## Contrôle budget
Estimer le coût de l’épisode entier, avec une marge réaliste de nouvelles tentatives et la postproduction. Un prix bas par tentative ne signifie pas forcément un prix bas par plan utilisable. Ne pas renvoyer automatiquement une demande incertaine ni contourner les contrôles fournisseur. Obtenir l’accord avant tout appel payant.

Suite : [Pipeline de production](production-pipeline.md).
