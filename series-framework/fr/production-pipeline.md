# Pipeline complet de production de séries IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Un workflow fiable sépare préproduction, génération, contrôle qualité et livraison finale. L’objectif est de produire des épisodes exploitables, pas simplement davantage de clips.

## Étapes
1. **Brief :** concept, public, récit, esthétique, format, durée, budget, droits.
2. **Préproduction :** bible validée, scénario, découpage, continuité, inventaire ; réutiliser les masters et créer seulement les variantes manquantes utiles.
3. **Pack scène :** références numérotées dans l’ordre d’import, prompt autonome, paramètres moteur, états entrée/sortie et coût estimé.
4. **Génération :** uniquement après accord explicite ; suivre IDs des tâches et résultats, éviter les doubles envois.
5. **Contrôle qualité :** examiner le fichier réel : défauts d’ouverture, identité, action, coupes, état final, audio, ratio et intégrité technique. Consigner les clips refusés et raisons. Un prompt validé n’est pas une vidéo validée.
6. **Montage et finition :** sélectionner les clips approuvés, assembler, retirer les frames indésirables, mixer le son autorisé, harmoniser la couleur, aligner les sous-titres au dialogue final et exporter master et formats de diffusion.
7. **Archivage :** conserver masters approuvés, clips originaux, décisions de montage, récapitulatif versionné, intrigues ouvertes et checkpoint de reprise. Seuls les faits validés entrent dans le canon.

## Exemple de structure de dossiers
```text
series/
  bible/
  assets/characters/CH01/v1/
  assets/environments/ENV01/v1/
  episodes/EP01/
    script.md
    continuity-working.md
    manifest.json
    scenes/S01/
      references/01_character.png
      references/02_character.png
      references/03_environment.png
      prompt.md
      settings.json
      qc.md
    edit/
    exports/
```
Les chemins sont des exemples, aucune image n’est incluse.

## Exemple de manifeste
```json
{
  "episode": "EP01",
  "status": "planned",
  "scenes": [
    {
      "id": "S01",
      "duration_seconds": 10,
      "assets": [],
      "prompt_status": "draft",
      "generation_status": "not_started",
      "review_status": "pending",
      "state_out": "lanterne toujours non réparée"
    }
  ]
}
```

## Contrôle final
Aucun asset obligatoire manquant. Aucun conflit de continuité bloquant. Prompts et durées vérifiés. Vidéos réelles examinées avant livraison. Droits et confidentialité contrôlés. Coûts et échecs consignés. Export vérifié. Canon mis à jour uniquement avec validation explicite ; reprise du prochain épisode sur la bonne branche chronologique.

Revenir à la [bible de série](series-bible.md) pour l’épisode suivant.
