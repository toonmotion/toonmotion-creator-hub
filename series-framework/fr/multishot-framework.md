# Framework de prompts vidéo multishot

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Le prompting multishot décrit plusieurs plans distincts au sein d’un clip, quand le moteur choisi le permet. Sinon, générer les plans séparément puis les monter. Les timecodes expriment une intention, pas une garantie de coupe exacte.

## Méthode
- Définir un objectif dramatique unique et les états de départ et de fin.
- Choisir quelques plans utiles. Attribuer des plages temporelles sans chevauchement dont la somme égale la durée.
- Indiquer pour chaque plan cadrage, angle, mouvement caméra, placement des acteurs, action visible, dialogue exact si nécessaire et type de coupe.
- Établir la géographie avant les gros plans. Utiliser des coupes franches si pertinentes ; éviter les morphings entre angles ou lieux sans rapport.
- Placer la correspondance des références avant les plans. Terminer par les contraintes d’identité et de son.
- Sans multishot ou audio natif, segmenter et conserver la liste de montage. Ne jamais utiliser une planche personnage comme image de départ narrative.

## Prompt à copier — 10 secondes
Exemple textuel pour un moteur dont la durée de 10 secondes, les références, l’audio et le multishot ont été vérifiés. Joindre de vrais assets, pas des noms de fichiers inexistants.
```text
LANTERN LANE | EP01-S01 | 10 s | 16:9 | AUDIO : dialogues FR et ambiance naturelle
ORDRE DES RÉFÉRENCES
01 = Mina (identité)
02 = Jules (identité)
03 = atelier de réparation (décor)
Intégrer le contenu des références à la scène, ne pas afficher les planches.

0–3 s — Plan d’ensemble à hauteur des yeux, travelling avant discret.
Mina examine la lanterne sur l’établi. Jules entre par la gauche.
3–7 s — Coupe franche vers un plan moyen à deux, sur l’axe établi.
Jules s’arrête près de l’établi : « Tu as trouvé la pièce ? »
Mina relève les yeux : « Pas encore. »
7–10 s — Coupe franche sur un insert de la lanterne incomplète, tenir le cadre.
Mina indique le logement vide ; la lanterne reste sur l’établi.
Fin sur le problème non résolu, pas sur une réparation.

Animation 3D stylisée et texturée, lumière d’atelier chaude, fenêtre froide.
Visages, proportions et tenues distincts ; une Mina, un Jules.
Pas de clones, échange d’identités, doublons miroir, morphings,
grille de références, texte incrusté ni watermark.
Ambiance naturelle, pas et dialogues exacts ; aucune musique de fond.
```

## Contrôle
Les intervalles couvrent 0–10 s sans trou ni chevauchement. Locuteurs et directions sont explicites. L’objet reste sur l’établi. Si la lecture minutée du dialogue dépasse la durée, segmenter avant génération. Examiner au retour premières images, coupes, état final et bande sonore.

Suite : [Direction caméra](camera-direction.md).
