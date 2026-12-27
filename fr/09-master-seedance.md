# Seedance — Master Prompt

Préparer une séquence visuelle structurée pour la variante disponible.

## Prompt

Utilise [version exacte du moteur], [mode], [durée autorisée], [ratio], [résolution autorisée]. Sujet : [personnage, identité et tenue]. Lieu : [géographie, époque, trois repères]. Action : [objectif, action observable, conséquence]. Références : [numéro d’import → rôle de chaque fichier]. Respecte chaque référence validée, sans afficher les planches dans la vidéo. Ne fais aucune substitution silencieuse d’asset.

Définis le mouvement de caméra avec départ, trajet et point d’arrivée. Pour une scène guidée par références, indiquer le rôle de chaque image, vidéo ou audio seulement si accepté par le mode. Si le mode impose un format depuis l’image, préserver ce format. Décris les états d’entrée et de sortie de chaque plan ; en image vers vidéo, privilégier une action continue et un seul cadrage. Ne jamais présumer que les variantes Flash et standard ont les mêmes capacités.

Si le mode accepte plusieurs plans, emploie des coupes franches aux timecodes indiqués. Sinon produis un prompt autonome par plan et assemble au montage. Les timecodes doivent totaliser la durée choisie. Dialogue : [locuteur, texte exact, langue], un locuteur à la fois ; son ambiant seulement si pris en charge. Pas de musique de fond ni de sous-titres ajoutés. Aucun clone, changement de tenue, morphing entre plans ou déplacement injustifié du décor.

## Contrôles avant génération

- Vérifier dans ToonMotion la variante, le mode, les durées, les formats, l’audio et les limites de références effectivement disponibles.
- Lier les fichiers dans l’ordre exact d’import ; n’utiliser la syntaxe de mentions que si le formulaire l’accepte.
- Faire un test court autorisé, puis comparer identité, positions, regard, tenue, géographie et son. Aucun résultat n’est garanti.
