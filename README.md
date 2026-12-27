# ToonMotion Creator Hub — V1.1 resource pack

Free, editable FR/EN prompt templates and production frameworks for original creative projects.
Ressources gratuites, modifiables en français/anglais, pour des productions originales.

## Catalogue / Catalog

| ID | Français | English |
|---|---|---|
| character-sheet | [Fiche personnage : un visage, quatre vues](fr/01-fiche-personnage.md) | [Character sheet: one character, four views](en/01-character-sheet.md) |
| environment-sheet | [Fiche décor : un lieu, deux angles qui raccordent](fr/02-fiche-decor.md) | [Environment sheet: one location, two matching angles](en/02-environment-sheet.md) |
| two-shot-scene | [Scène en deux plans : tester un raccord](fr/03-scene-deux-plans.md) | [Two-shot scene: test a continuity cut](en/03-two-shot-scene.md) |
| prop-sheet | [Fiche objet : le même accessoire sous trois angles](fr/04-fiche-objet.md) | [Prop sheet: one object, three angles](en/04-prop-sheet.md) |
| smartphone-video | [Vidéo smartphone : une prise naturelle, pas une publicité lisse](fr/05-video-smartphone.md) | [Smartphone video: a natural take, not a polished commercial](en/05-smartphone-video.md) |
| kling-master | [Kling 4.5 — Master Prompt](fr/06-master-kling-45.md) | [Kling 4.5 — Master Prompt](en/06-kling-45-master.md) |
| muse-master | [Muse Video 2 — Master Prompt](fr/07-master-muse-2.md) | [Muse Video 2 — Master Prompt](en/07-muse-2-master.md) |
| happywan-master | [HappyWan — Master Prompt](fr/08-master-happywan.md) | [HappyWan — Master Prompt](en/08-happywan-master.md) |
| seedance-master | [Seedance — Master Prompt](fr/09-master-seedance.md) | [Seedance — Master Prompt](en/09-seedance-master.md) |
| ugc-ad | [Publicité UGC — hook, preuve, CTA](fr/10-publicite-ugc.md) | [UGC ad — hook, proof, CTA](en/10-ugc-ad.md) |
| animated-series | [Série animée 3D — bible de production](fr/11-serie-animee-3d.md) | [3D animated series — production bible](en/11-3d-animated-series.md) |
| art-direction | [Direction artistique — lookbook](fr/12-direction-artistique.md) | [Art direction — lookbook](en/12-art-direction.md) |
| storyboard | [Storyboard — de l’histoire aux plans](fr/13-storyboard.md) | [Storyboard — from story to shots](en/13-storyboard.md) |
| dialogue-lipsync | [Dialogues — voix et synchronisation labiale](fr/14-dialogues-lipsync.md) | [Dialogue — voice and lip sync](en/14-dialogue-lipsync.md) |
| continuity | [Script Supervisor — continuité entre scènes](fr/15-continuite-scenes.md) | [Script Supervisor — scene continuity](en/15-scene-continuity.md) |
| multishot-general | [Multishot Framework — universel](fr/16-multishot-universel.md) | [Multishot Framework — universal](en/16-multishot-universal.md) |
| multishot-manga | [Multishot Framework — manga / anime 2D](fr/17-multishot-manga.md) | [Multishot Framework — manga / 2D anime](en/17-multishot-manga.md) |
| multishot-3d | [Multishot Framework — animation 3D cinéma](fr/18-multishot-animation-3d.md) | [Multishot Framework — cinematic 3D animation](en/18-multishot-3d-animation.md) |
| multishot-combat | [Multishot Framework — combat fictif](fr/19-multishot-combat.md) | [Multishot Framework — fictional combat](en/19-multishot-combat.md) |
| multishot-comics | [Multishot Framework — comics](fr/20-multishot-comics.md) | [Multishot Framework — comics](en/20-multishot-comics.md) |
| multishot-cinematic | [Multishot Framework — cinéma réaliste](fr/21-multishot-cinema-realiste.md) | [Multishot Framework — live-action cinema](en/21-multishot-live-action.md) |
| multishot-comedy | [Multishot Framework — comédie dialoguée](fr/22-multishot-comedie.md) | [Multishot Framework — dialogue comedy](en/22-multishot-comedy.md) |
| multishot-smartphone | [Multishot Framework — smartphone / vlog](fr/23-multishot-smartphone.md) | [Multishot Framework — smartphone / vlog](en/23-multishot-smartphone.md) |

## Intégration / Integration

- Décompresser à la racine d'un dépôt GitHub public dédié ; ne pas y placer de secrets, de fichiers clients ni de code privé.
- `catalog.json` : identifiants stables, catégories, titres, descriptions, texte à copier, chemin Markdown relatif. `targetEngine` est une intention éditoriale, pas une certification de compatibilité.
- Catégories : `characters`, `environment-props`, `video-prompts`, `production-guides`, `multishot`.
- Les frameworks sont des instructions de préparation à utiliser dans un assistant textuel ; leur sortie (prompt par scène ou plan) est à copier ensuite dans ToonMotion. Ils ne sont pas tous des prompts vidéo à coller tels quels.
- Les modèles ciblés sont des points de départ à adapter à la variante et au mode réellement disponibles dans ToonMotion. Les exemples de 15 secondes ne déclarent pas une durée compatible avec tous les moteurs. Aucun essai vidéo réel n'a été effectué.
- V1 sans modification des moteurs, de la base, des crédits ni des parcours existants. Tester la lecture du catalogue, les liens, les téléchargements, la copie, les filtres et la langue FR/EN en prévisualisation avant publication.
- Markdown files are downloadable and contain the template plus checks. The JSON prompt field contains only the copyable prompt. Treat catalog content as untrusted data in the web UI; render Markdown safely (no raw HTML/script), validate paths and fall back to a local copy if unavailable.
- No license for redistribution of third-party assets is implied; these templates contain no third-party reference images. Choose publication terms before releasing the repository.
