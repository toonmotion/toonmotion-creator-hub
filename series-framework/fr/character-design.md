# Design de personnages IA et planches de référence

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Une planche personnage est une référence d’identité, pas un storyboard ni une image de départ. Elle rend les traits récurrents explicites et sert de master aux futures variantes.

## Méthode
- Attribuer un ID permanent. Concevoir silhouette, visage, proportions, cheveux et style vestimentaire distinctifs. Utiliser des designs originaux ou autorisés.
- Créer une planche lisible avec face, trois-quarts, profil et dos si utile. Garder échelle, tenue, éclairage et proportions identiques. Prévoir une planche d’expressions séparée si nécessaire.
- Examiner l’image réelle : pas de membres supplémentaires, de traits contradictoires, d’asymétrie inversée ni de changement vestimentaire inexpliqué. Enregistrer le fichier approuvé et sa version.
- Produire les variantes depuis le master approuvé et non la dernière variante générée. Décrire uniquement le changement voulu, par exemple un imperméable ou une expression.
- Importer la planche seulement dans un mode acceptant les références d’identité. En image vers vidéo, fabriquer une composition narrative correspondant au plan.

## Fiche personnage
```yaml
id: CH01
name: "[nom]"
identity: "[tranche d’âge, visage, carnation, cheveux, proportions]"
silhouette: "[forme reconnaissable]"
height_relative: "[comparaison connue ou inconnue]"
fixed_details: ["[signes distinctifs]"]
wardrobe: "[style et IDs de tenues validées]"
master: "[chemin réel et version]"
voice_direction: "[langue, accent, tessiture, débit]"
forbidden_changes: ["[ex. pas de lunettes]"]
status: proposed
```

## Exemple de prompt image
Mina, personnage fictif original, jeune adulte apprentie réparatrice, cheveux foncés courts et bouclés, visage rond, imperméable moutarde, pantalon marine, bottines pratiques. Planche plein pied, quatre vues du même individu : face, trois-quarts, profil et dos. Même échelle, proportions et tenue, lumière studio douce et neutre, fond gris uni, aucun texte, aucune autre personne. Animation 3D stylisée, tissus texturés et proportions expressives.

## Validation
Comparer les vues à échelle égale. Le master ne devient validé qu’après acceptation du créateur. Ne jamais inventer une image manquante, un identifiant de voix ou des mensurations. Consigner provenance et droits avant diffusion publique.

Suite : [Cohérence des personnages](character-consistency.md).
