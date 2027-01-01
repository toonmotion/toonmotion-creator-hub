# Dialogues IA et continuité des voix

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · [Framework index](../README.md)

Le dialogue est une interprétation, pas un paragraphe. Écrire ce que dit chaque personnage, sa manière de le dire et la réaction de celui qui écoute.

## Méthode
- Tenir une fiche vocale par personnage récurrent : langue, accent, timbre, tessiture, débit, registre, émotion de référence. Références vocales autorisées uniquement si le moteur les accepte.
- Attribuer les répliques exactes aux IDs stables. Préciser l’ordre des prises de parole. Éviter les chevauchements sauf nécessité et support.
- Minuter une lecture avec respirations, réactions et silences. Répartir les longs échanges entre clips plutôt que forcer un débit précipité.
- Décrire naturellement le regard et le visage : l’auditeur réagit sans articuler la réplique de l’autre. Ne pas demander un clonage vocal exact si le moteur ne le permet pas.
- Sans audio natif, exporter les dialogues pour enregistrement/doublage et synchronisation labiale si pertinente. Vérifier la lecture réelle avant acceptation.
- Séparer ambiances et bruitages de la musique optionnelle ; par défaut, pas de musique de fond dans les générations dialoguées. Ajouter les sous-titres au montage depuis la bande son finale.

## Fiche voix et dialogues
```yaml
voice:
  character: CH01
  language: fr
  accent: "[description validée]"
  timbre: "[description]"
  pace: "[description]"
  reference: "[fichier autorisé ou aucun]"
dialogue:
  - speaker: CH02
    line: "Tu as trouvé la pièce ?"
    emotion: inquiet, réservé
  - speaker: CH01
    line: "Pas encore."
    emotion: déçue, concentrée
```

## Prompt sonore
Un seul locuteur à la fois, répliques exactes en français, débit naturel. Jules s’adresse à Mina ; Mina relève les yeux avant de répondre. L’auditeur reste silencieux et réagit naturellement. Ambiance calme, pas et petits bruits d’outils. Aucune musique ni sous-titres automatiques.

## Contrôle
Vérifier les mots réellement prononcés, le locuteur, l’intelligibilité, le débit naturel, la synchronisation labiale si pertinente et les sons indésirables. Les sous-titres issus du scénario restent provisoires tant qu’ils ne sont pas alignés à la vidéo finale.

Suite : [Choix du moteur](engine-selection.md).
