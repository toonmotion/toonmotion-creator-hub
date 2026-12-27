# Multishot Framework — manga / anime 2D

Une séquence originale à l’esthétique manga animée.

## Prompt

Agis comme réalisateur et chef opérateur. À partir de [scénario], [direction artistique], [personnages et références], [lieu], [moteur/version/mode], [durée totale], [ratio], prépare la scène sans lancer de génération. Donne d’abord l’objectif narratif et la liste numérotée des références (ID, rôle, version, ordre d’import), puis un état d’entrée et de sortie par personnage et lieu. Crée un tableau de plans : timecodes, durée, composition, axe/position caméra, action et jeu, dialogue exact/son, raccord entrée/sortie. Rédige ensuite un prompt vidéo autonome prêt à copier, ou un prompt par clip si le mode nécessite des plans séparés. N’invente pas de référence disponible ni de capacité du moteur.

Contours nets, aplats cel-shading, ombres dessinées, poses expressives et économie de mouvement. Alterner plan d’établissement, regard, détail symbolique et pose forte. Les lignes de vitesse servent uniquement l’action ; conserver visage, coiffure, costume, échelle et axe. Pas de bulles ni de cases à l’écran sauf demande pour une planche fixe.

Si le mode accepte plusieurs plans, emploie des coupes franches aux timecodes indiqués. Sinon produis un prompt autonome par plan et assemble au montage. Les timecodes doivent totaliser la durée choisie. Dialogue : [locuteur, texte exact, langue], un locuteur à la fois ; son ambiant seulement si pris en charge. Pas de musique de fond ni de sous-titres ajoutés. Aucun clone, changement de tenue, morphing entre plans ou déplacement injustifié du décor.

## Exemple de découpage

Exemple illustratif de 15 secondes ; adapter aux durées réellement autorisées, ou découper en clips.

- 0–3 s : plan large du lieu.
- 3–6 s : gros plan regard, tension.
- 6–9 s : insert main ou objet.
- 9–12 s : pose/action décisive.
- 12–15 s : réaction en plan serré.

## Contrôles avant génération

- Vérifier dans ToonMotion la variante, le mode, les durées, les formats, l’audio et les limites de références effectivement disponibles.
- Lier les fichiers dans l’ordre exact d’import ; n’utiliser la syntaxe de mentions que si le formulaire l’accepte.
- Faire un test court autorisé, puis comparer identité, positions, regard, tenue, géographie et son. Aucun résultat n’est garanti.
