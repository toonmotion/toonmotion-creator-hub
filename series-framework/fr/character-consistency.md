# Maintenir la cohérence des personnages IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

La cohérence repose sur la réutilisation des références, l’état explicite des scènes et le contrôle visuel. Une description seule ne garantit pas un résultat identique.

## Méthode
1. Séparer les invariants d’identité (visage, âge, morphologie, signes distinctifs, direction de voix validée) des états variables (tenue, blessure, humeur, objets, vêtements mouillés).
2. Tenir un registre des masters approuvés et des variantes vestimentaires. Reprendre l’état pertinent dans la chronologie du récit, pas celui du dernier rendu.
3. Importer uniquement les références utiles dans un ordre fixe et les associer au personnage dans le prompt. Sans support des références, utiliser une image de départ narrative ou accepter un risque accru de dérive.
4. À chaque coupe, respecter positions, direction à l’écran, possession des objets, tenue et attribution des dialogues. Un exemplaire de chaque personnage récurrent sauf nécessité scénarisée.
5. Comparer chaque plan livré au master et au plan précédent validé ; écarter les inversions d’identité, clones inexpliqués, reflets involontaires et changements de proportions. Consigner les écarts plutôt que modifier silencieusement le canon.

## Registre de continuité
| Scène | Personnage | État entrée | État sortie | Cause | Version référence |
|---|---|---|---|---|---|
| EP01-S01 | CH01 Mina | veste sèche ; clé sur établi | veste sèche ; clé en main | prend la clé | CH01-v1 |
| EP01-S02 | CH01 Mina | veste sèche ; clé en main | veste mouillée ; clé en main | sort sous la pluie | CH01-v1 + variante pluie |

Ces références illustratives ne représentent pas des fichiers d’assets réels.

## Contrainte de prompt à copier
Maintenir chaque identité distincte et reconnaissable. Préserver visage, proportions, échelle relative et vêtements de la référence approuvée. Garder l’état de départ et montrer uniquement les changements scénarisés. Aucun doublon, échange de voix, copie miroir ou fusion d’identités. Montrer le contenu des références dans la scène, jamais une planche de références affichée.

## Correction
En cas de dérive, simplifier le clip, retirer les références inutiles ou générer un seul plan à partir d’une image de départ préparée. Contrôler avant de payer une nouvelle tentative. Aucune méthode ne garantit une cohérence parfaite.

Suite : [Construction du monde](world-building.md).
