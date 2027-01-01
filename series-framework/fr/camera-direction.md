# Direction caméra cinématographique pour la vidéo IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Le mouvement caméra est motivé par l’attention et l’émotion, pas par la décoration. Préciser ce que le public doit voir et quand.

## Vocabulaire des plans
| Plan | Usage | Direction |
|---|---|---|
| Ensemble | Géographie | Relations et entrées visibles |
| Moyen à deux | Échange | Locuteurs et placement lisibles |
| Amorçe / champ-contrechamp | Conversation | Respecter regards et axe |
| Gros plan | Réaction | Isoler une émotion ou révélation |
| Insert | Indice / objet | Montrer le détail narratif exact |
| Suivi | Déplacement | Accompagner le sujet dans un espace connu |

## Vocabulaire des mouvements
Fixe pour tension ou lisibilité ; travelling avant pour souligner ; arrière pour révéler ; panoramique pour suivre latéralement ; bascule pour révéler verticalement ; caméra portée discrète pour l’immédiateté. Un mouvement principal par plan sauf nécessité. Un zoom n’est pas un déplacement physique de caméra.

## Composition et montage
- Établir les positions gauche/droite à l’écran et l’axe des 180°. Garder les regards et directions de déplacement cohérents entre les coupes.
- Protéger visages, mains et accessoires clés du recadrage. Un crop 9:16 centré dans un master 16:9 ne conserve qu’environ 31,6 % de sa largeur ; utiliser des guides et contrôler les plans importants. Un cadrage vertical natif peut être préférable.
- Utiliser plans de coupe, réactions et inserts motivés ; éviter l’agitation permanente ou les secousses excessives.
- Le vocabulaire d’objectifs guide la perspective, mais la focale et la profondeur de champ générées ne reproduisent pas nécessairement l’optique réelle.

## Structure de prompt
```text
[taille de plan], [hauteur/angle caméra], [cadre et positions écran],
[un mouvement motivé], [déplacement du sujet], [point de netteté],
[lumière], [coupe ou maintien].
```

Exemple : plan moyen à deux à hauteur des yeux, Mina à gauche et Jules à droite, caméra fixe, profondeur discrète, Mina regarde Jules, lanterne visible entre eux ; lumière pratique chaude, couper sur l’objet seulement après le regard.

## Contrôle
Vérifier lisibilité, motivation du mouvement, raccord des regards, sujet utile et recadrage. Si le mouvement change l’identité ou la géographie, simplifier le plan ; ne pas accepter une dérive comme effet caméra.

Suite : [Framework dialogue](dialogue-framework.md).
