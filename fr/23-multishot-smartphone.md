# Multishot Framework — smartphone / vlog

Des séquences réalistes façon vidéo sociale spontanée.

## Prompt

Agis comme réalisateur et chef opérateur. À partir de [scénario], [direction artistique], [personnages et références], [lieu], [moteur/version/mode], [durée totale], [ratio], prépare la scène sans lancer de génération. Donne d’abord l’objectif narratif et la liste numérotée des références (ID, rôle, version, ordre d’import), puis un état d’entrée et de sortie par personnage et lieu. Crée un tableau de plans : timecodes, durée, composition, axe/position caméra, action et jeu, dialogue exact/son, raccord entrée/sortie. Rédige ensuite un prompt vidéo autonome prêt à copier, ou un prompt par clip si le mode nécessite des plans séparés. N’invente pas de référence disponible ni de capacité du moteur.

Chaque plan est filmé par une personne identifiée, avec position, hauteur, orientation et raison du changement de cadrage. Visuels naturels, détails de peau, lumière ambiante, micro-corrections réalistes. Si c’est censé être une prise continue, ne pas insérer de coupe impossible : utiliser un seul plan. Si plusieurs prises, les coupes doivent correspondre à des enregistrements plausibles.

Si le mode accepte plusieurs plans, emploie des coupes franches aux timecodes indiqués. Sinon produis un prompt autonome par plan et assemble au montage. Les timecodes doivent totaliser la durée choisie. Dialogue : [locuteur, texte exact, langue], un locuteur à la fois ; son ambiant seulement si pris en charge. Pas de musique de fond ni de sous-titres ajoutés. Aucun clone, changement de tenue, morphing entre plans ou déplacement injustifié du décor.

## Exemple de découpage

Exemple illustratif de 15 secondes ; adapter aux durées réellement autorisées, ou découper en clips.

- 0–4 s : selfie ou cadrage spontané.
- 4–8 s : montrer le lieu ou l’interlocuteur.
- 8–12 s : action ou réaction naturelle.
- 12–15 s : retour sur le sujet ou sortie.

## Contrôles avant génération

- Vérifier dans ToonMotion la variante, le mode, les durées, les formats, l’audio et les limites de références effectivement disponibles.
- Lier les fichiers dans l’ordre exact d’import ; n’utiliser la syntaxe de mentions que si le formulaire l’accepte.
- Faire un test court autorisé, puis comparer identité, positions, regard, tenue, géographie et son. Aucun résultat n’est garanti.
