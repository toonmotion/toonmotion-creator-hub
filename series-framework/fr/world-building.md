# Construire les décors et leur continuité

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Concevoir les environnements comme des lieux réutilisables à la géographie stable. Une pièce récurrente doit rester reconnaissable lorsque la caméra bouge ou que le temps passe.

## Méthode
- Attribuer un ID de lieu et une référence approuvée montrant architecture, accès, fenêtres et mobilier distinctif.
- Créer les autres angles utiles depuis le même agencement. Maintenir relations spatiales et orientation ; ne pas retourner une image pour inventer un contrechamp.
- Séparer les éléments fixes des états temporaires : heure, météo, portes ouvertes, éclairage, foule, objets mobiles.
- Noter l’axe caméra et les directions d’entrée/sortie. En franchissant l’axe, utiliser une transition motivée ou rétablir la géographie.
- Suivre à part les accessoires importants pour l’histoire, leur localisation et leur détenteur. Réutiliser leurs designs validés. Ajouter des figurants distincts si pertinent, sans doublons accidentels des protagonistes.

## Fiche lieu et objet
```yaml
location_id: ENV01
name: "[lieu]"
master: "[chemin et version]"
fixed_landmarks: ["[porte, fenêtre, comptoir]"]
layout: "[relations spatiales]"
state: "[heure/météo/lumières]"
camera_axis: "[ligne établie]"
prop:
  id: OBJ01
  design: "[description visuelle]"
  holder_or_position: "[localisation actuelle]"
```

## Exemple — atelier de réparation
Dans le plan d’ensemble, la porte est à gauche de l’écran, l’établi au fond et la fenêtre à droite. La lanterne reste sur l’établi tant que Mina ne l’a pas soulevée. La version de fin de journée change la lumière, pas le plan du lieu. Un contrechamp montre l’entrée depuis l’intérieur, sans inverser artificiellement fenêtre et établi.

## Contrôle
Vérifier positions des accès, direction de la lumière, échelle, détails d’époque et emplacement des accessoires narratifs. Une géographie inconnue reste proposée jusqu’à validation. La météo peut changer ; un nouvel agencement nécessite une raison scénarisée.

Suite : [Écriture des épisodes](episode-writing.md).
