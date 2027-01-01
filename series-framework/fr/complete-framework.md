# Démarrer une production avec ToonMotion
Ce guide sert de référence dans ChatGPT, Claude, Gemini et les assistants acceptant le Markdown. Importer le guide intégral ou les modules utiles, ainsi que le scénario et les assets autorisés. Un assistant ne peut pas connaître un fichier non reçu ni générer de vidéo sans outil adapté et autorisation.

## Instructions à copier
```text
Agis comme mon assistant de production de séries IA selon le ToonMotion Series Production Framework.
Lis ma bible, mon scénario et mes références approuvées avant de proposer des changements.
Sépare les faits validés des propositions. Préserve identités, chronologie,
géographie, tenues, objets et voix. Clarifie seulement les décisions
manquantes qui modifient réellement la production.
Prépare un découpage scène par scène, un manifeste d’assets numérotés,
des états de continuité entrée/sortie et des prompts vidéo autonomes à copier,
adaptés au moteur et au mode exacts que je choisis. Vérifie les limites
réelles du moteur avant de promettre des fonctionnalités.
Si un asset manque, indique-le comme manquant sans inventer de fichier.
Utilise un multishot minuté si compatible ; sinon sépare les clips.
Contrôle timing des dialogues, continuité, références, cadrage et audio.
Ne dépense aucun crédit et ne génère aucune vidéo sans autorisation explicite.
Livre un checkpoint de production et signale les points non vérifiés.
```

## Brief de départ
- Histoire originale / scénario de l’épisode :
- Assets existants validés :
- Direction artistique :
- Moteur et mode :
- Format / durée / langue :
- Budget et autorisation :
- Contraintes de continuité connues :

Commencer par la bible, puis suivre les modules dans l’ordre de l’index.

---

# Créer une bible de série IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Une bible de série est la référence commune de l’histoire, de la direction artistique et de la production. Elle précède la création des personnages récurrents et des plans. Un prompt décrit un clip ; la bible définit le monde que tous les clips respectent.

## Méthode
1. Fixer le concept, le public, le genre, le ton, le médium visuel, la durée et le format de diffusion.
2. Définir les règles du monde : époque, géographie, technologie, limites des événements extraordinaires et lieux récurrents.
3. Identifier le conflit central, la distribution, les relations et les intrigues ouvertes. Distinguer ce que le public sait de ce que chaque personnage sait.
4. Décrire le langage visuel : palette, matières, lumière, règles caméra, animation ou prise de vues réelle, politique audio.
5. Associer chaque fait validé à sa source et à sa révision. Les idées non approuvées restent des propositions. Tenir un état de travail séparé pour les épisodes en préparation.

## Modèle réutilisable
```yaml
series: "[titre]"
revision: "0.1"
status: proposed
premise: "[une phrase]"
audience: "[public]"
genre_and_tone: "[genre, registre émotionnel]"
world_rules: ["[règle]"]
visual_direction: "[médium, palette, lumière, matières]"
format: "[ratio master, ratio diffusion, durée]"
audio_policy: "[dialogues, ambiance, décision musique]"
cast: ["CH01", "CH02"]
locations: ["ENV01"]
open_threads: ["[question non résolue]"]
approved_sources: []
```

## Exemple — Lantern Lane
Exemple fictif original utilisé dans ce framework. Dans une ville côtière, Mina, apprentie réparatrice, et Jules, coursier, doivent remettre en état la lanterne d’un phare avant une tempête. Intérieurs ambre, lumière extérieure froide, animation 3D stylisée et ancrée dans le réel, silhouettes expressives, pas de musique de fond pendant les clips de dialogue. La pièce manquante de la lanterne est une intrigue ouverte, pas un fait résolu.

## Contrôle
- Un collaborateur peut-il résumer la série en une phrase ?
- Les règles permettent-elles de rejeter une proposition incompatible ?
- Chaque fait validé a-t-il une source ? Les questions ouvertes sont-elles consignées ?
- La bible distingue-t-elle un épisode prévu d’un épisode diffusé ?

Suite : Design des personnages.


---

# Design de personnages IA et planches de référence

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Suite : Cohérence des personnages.


---

# Maintenir la cohérence des personnages IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Suite : Construction du monde.


---

# Construire les décors et leur continuité

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Suite : Écriture des épisodes.


---

# Écrire des épisodes pour une série IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Écrire d’abord pour l’histoire, puis diviser le scénario en générations réalisables. Un clip ne correspond pas automatiquement à une scène entière ; une scène ne correspond pas automatiquement à un épisode.

## Méthode
1. Définir la question de l’épisode, la situation initiale, l’escalade, le tournant et la fin.
2. Donner à chaque scène un objectif : révélation, évolution de relation, obstacle ou résolution. Supprimer les répétitions sans fonction.
3. Attribuer IDs de scène, participants, lieu, temps du récit, durée estimée et actions. Rédiger les dialogues exacts avec les locuteurs.
4. Comparer la continuité à la bible validée : connaissances, chronologie, relations, tenues et objets. Flashbacks et actions parallèles suivent des branches distinctes.
5. Découper en clips selon les véritables contraintes de durée, références et audio du moteur. Garder l’histoire intacte ; répartir aux coupes motivées plutôt que précipiter les dialogues.
6. Prévoir réactions, déplacements et respiration. Lire les dialogues à voix haute ou minuter une voix témoin avant de fixer la durée.

## Extrait d’épisode de 30 secondes (illustratif)
| Scène | Temps | Action dramatique | Changement d’état |
|---|---|---|---|
| EP01-S01 | 0–10 s | Mina inspecte la lanterne ; Jules arrive | apprend qu’une pièce manque |
| EP01-S02 | 10–20 s | Jules découvre une clé sur l’établi | clé transférée à Jules |
| EP01-S03 | 20–30 s | ils regardent la tempête | décident de partir ; quête ouverte |

## Fiche scène
```yaml
scene: EP01-S01
track: MAIN
story_time: "[temps relatif]"
purpose: "[ce qui change]"
cast: ["CH01","CH02"]
location: ENV01
state_in: "[faits connus]"
action: "[actions visibles]"
dialogue: ["CH02: Tu as trouvé la pièce ?"]
state_out: "[faits modifiés]"
duration_target_s: 10
```

## Contrôle
Chaque action est-elle filmable ? Chaque locuteur sait-il ce que suppose sa réplique ? Une intrigue ouverte est-elle résolue accidentellement ? Compter la durée réelle prévue, pas la longueur du prompt. Garder les modifications à l’état de travail jusqu’à validation explicite.

Suite : Framework multishot.


---

# Framework de prompts vidéo multishot

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Le prompting multishot décrit plusieurs plans distincts au sein d’un clip, quand le moteur choisi le permet. Sinon, générer les plans séparément puis les monter. Les timecodes expriment une intention, pas une garantie de coupe exacte.

## Méthode
- Définir un objectif dramatique unique et les états de départ et de fin.
- Choisir quelques plans utiles. Attribuer des plages temporelles sans chevauchement dont la somme égale la durée.
- Indiquer pour chaque plan cadrage, angle, mouvement caméra, placement des acteurs, action visible, dialogue exact si nécessaire et type de coupe.
- Établir la géographie avant les gros plans. Utiliser des coupes franches si pertinentes ; éviter les morphings entre angles ou lieux sans rapport.
- Placer la correspondance des références avant les plans. Terminer par les contraintes d’identité et de son.
- Sans multishot ou audio natif, segmenter et conserver la liste de montage. Ne jamais utiliser une planche personnage comme image de départ narrative.

## Prompt à copier — 10 secondes
Exemple textuel pour un moteur dont la durée de 10 secondes, les références, l’audio et le multishot ont été vérifiés. Joindre de vrais assets, pas des noms de fichiers inexistants.
```text
LANTERN LANE | EP01-S01 | 10 s | 16:9 | AUDIO : dialogues FR et ambiance naturelle
ORDRE DES RÉFÉRENCES
01 = Mina (identité)
02 = Jules (identité)
03 = atelier de réparation (décor)
Intégrer le contenu des références à la scène, ne pas afficher les planches.

0–3 s — Plan d’ensemble à hauteur des yeux, travelling avant discret.
Mina examine la lanterne sur l’établi. Jules entre par la gauche.
3–7 s — Coupe franche vers un plan moyen à deux, sur l’axe établi.
Jules s’arrête près de l’établi : « Tu as trouvé la pièce ? »
Mina relève les yeux : « Pas encore. »
7–10 s — Coupe franche sur un insert de la lanterne incomplète, tenir le cadre.
Mina indique le logement vide ; la lanterne reste sur l’établi.
Fin sur le problème non résolu, pas sur une réparation.

Animation 3D stylisée et texturée, lumière d’atelier chaude, fenêtre froide.
Visages, proportions et tenues distincts ; une Mina, un Jules.
Pas de clones, échange d’identités, doublons miroir, morphings,
grille de références, texte incrusté ni watermark.
Ambiance naturelle, pas et dialogues exacts ; aucune musique de fond.
```

## Contrôle
Les intervalles couvrent 0–10 s sans trou ni chevauchement. Locuteurs et directions sont explicites. L’objet reste sur l’établi. Si la lecture minutée du dialogue dépasse la durée, segmenter avant génération. Examiner au retour premières images, coupes, état final et bande sonore.

Suite : Direction caméra.


---

# Direction caméra cinématographique pour la vidéo IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Suite : Framework dialogue.


---

# Dialogues IA et continuité des voix

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Suite : Choix du moteur.


---

# Choisir un moteur de génération vidéo IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

Choisir le moteur selon les besoins de la scène, pas un classement universel. Noms, fonctionnalités, prix et accès évoluent ; une fonctionnalité du site fournisseur n’est pas forcément disponible dans chaque API ou plateforme.

## Tableau de décision
| Besoin | Workflow recommandé si pris en charge |
|---|---|
| Plusieurs personnages récurrents et décor précis | Références multiples image/assets |
| Composition initiale fidèle | Image vers vidéo avec image narrative de départ |
| Composition finale précise | Images de départ et d’arrivée compatibles pour un plan continu |
| Pas d’identité préétablie | Texte vers vidéo |
| Plusieurs coupes dans un clip | Multishot natif, sinon clips séparés |
| Dialogue parlé | Audio natif vérifié, sinon postproduction |
| Action complexe ou longue | Clips courts assemblés au montage |

## Vérifier avant de dépenser
Consigner modèle et variante exacts, plateforme/API, date de vérification, mode, types et nombre de références acceptés, durée/résolution/ratio, audio, prix affiché au membre et droits/limites. Vérifier l’intégration réelle plutôt qu’une annonce commerciale. HappyWan, Kling, Seedance, Veo, Vidu et d’autres familles sont des candidats ; ce guide ne promet volontairement aucune capacité ou aucun tarif actuel.

## Protocole de test
Utiliser la même scène validée, les mêmes références, durée et résolution quand comparables. Documenter les adaptations nécessaires. Fixer les critères en amont : identité, continuité spatiale, jeu, caméra, dialogue, défauts, délai et coût total. Consigner toutes les tentatives, y compris les échecs ; ne pas comparer uniquement les meilleurs résultats sans le préciser.

```yaml
test_id: "[ID]"
engine_variant: "[exact]"
mode: "[mode]"
verification_source: "[documentation ou interface observée]"
verified_on: "[date]"
reference_manifest: "[fichier]"
settings: "[durée, ratio, résolution, audio]"
estimated_cost: "[devise ou crédits]"
observed_result: "[non testé tant que non exécuté]"
decision: "[accepter/refuser et pourquoi]"
```

## Contrôle budget
Estimer le coût de l’épisode entier, avec une marge réaliste de nouvelles tentatives et la postproduction. Un prix bas par tentative ne signifie pas forcément un prix bas par plan utilisable. Ne pas renvoyer automatiquement une demande incertaine ni contourner les contrôles fournisseur. Obtenir l’accord avant tout appel payant.

Suite : Pipeline de production.


---

# Pipeline complet de production de séries IA

**ToonMotion Series Production Framework · v1.0.0**  
[ToonMotion.io](https://toonmotion.io) · Framework index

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

Revenir à la bible de série pour l’épisode suivant.

