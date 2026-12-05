# Éclairage

- [Éclairage sur mouvement avec luminosité adaptative](#éclairage-sur-mouvement-avec-luminosité-adaptative) — `eclairage_mouvement.yaml`
- [Éclairage extérieur sur détection de personne](#éclairage-extérieur-sur-détection-de-personne) — `eclairage_sonnette.yaml`
- [Décorations de Noël selon les horaires et la présence](#décorations-de-noël-selon-les-horaires-et-la-présence) : `decorations_noel.yaml`

---

## Éclairage sur mouvement avec luminosité adaptative

`eclairage_mouvement.yaml` — à instancier **une fois par pièce**.

### Fonctionnement

1. Un capteur de mouvement de la pièce passe à « détecté ».
2. Si la luminosité mesurée est sous le seuil (ou qu'aucune lumière n'est
   allumée et qu'aucun capteur de luminosité n'est renseigné), les lumières sont
   allumées avec la luminosité et la température de couleur du moment — réglages
   de jour ou de nuit selon la plage horaire.
3. Juste après la transition, l'automatisation relève une **empreinte** de
   chaque lumière (état + luminosité effective).
4. L'automatisation attend que **tous** les capteurs soient retombés, puis
   décompte le délai d'extinction. Un nouveau mouvement pendant ce délai relance
   le cycle (`mode: restart`).
5. À l'extinction, chaque lumière est comparée à son empreinte. Celles qui ont
   changé entre-temps sont laissées allumées.

### Détection d'une intervention manuelle

L'empreinte est la seule mémoire utilisée : **aucun helper `input_*` n'est à
créer**. Ce que cela couvre et ce que cela ne couvre pas :

- Une lumière tamisée, éteinte puis rallumée, ou modifiée par une scène pendant
  le délai d'extinction ne sera **pas** éteinte automatiquement.
- Une lumière allumée à la main alors qu'il n'y a aucun mouvement n'est pas
  concernée : l'automatisation ne se déclenche pas.
- En revanche, si un mouvement est détecté après un réglage manuel, le cycle
  reprend la main et réapplique la luminosité cible. C'est le comportement voulu
  pour que la pièce ne reste pas figée sur un réglage oublié ; utiliser une
  *entité de blocage* pour neutraliser complètement l'automatisation.
- Un redémarrage de Home Assistant pendant le délai d'extinction perd
  l'exécution en cours : les lumières restent allumées jusqu'au mouvement
  suivant.

### Seuil de luminosité

La condition de luminosité n'est évaluée que lorsque **toutes les lumières
pilotées sont éteintes**. Sans cette précaution, une lampe allumée par
l'automatisation ferait remonter la mesure au-dessus du seuil et bloquerait la
prolongation du cycle au mouvement suivant.

Avec plusieurs capteurs, c'est la valeur la plus basse qui compte. Si aucun
capteur ne renvoie de valeur numérique, le seuil est ignoré.

### Options

| Option | Défaut | Rôle |
| --- | --- | --- |
| Seuil de luminosité | 20 lx | Ignoré si aucun capteur n'est renseigné. |
| Délai avant extinction | 2 min | Décompté une fois tous les capteurs retombés. |
| Début / fin du mode nuit | 22:00 → 07:00 | Plage passant minuit gérée. |
| Luminosité jour / nuit | 100 % / 25 % | |
| Température de couleur jour / nuit | 4000 K / 2200 K | **0 = ne pas envoyer**, pour les lumières non réglables en blanc. |
| Durée de transition | 1 s | Envoyée à l'allumage et à l'extinction. |
| Respecter les réglages manuels | activé | Voir plus haut. |
| Entités de blocage | — | Tant qu'une est à `on`, l'automatisation ne fait rien. |

### Notes

- Les lumières sont sélectionnées par entité (et non par cible) : le blueprint a
  besoin de la liste pour relever l'empreinte et n'éteindre qu'un sous-ensemble.
- `transition` est envoyée systématiquement. Les intégrations qui ne la
  supportent pas l'ignorent, parfois avec un avertissement dans le journal :
  mettre 0 dans ce cas.
- Si la température de couleur est renseignée alors qu'une lumière ne la
  supporte pas, l'appel échoue pour cette lumière. Créer une instance séparée
  par type de lumière, ou mettre 0.
- L'attente de fin de mouvement n'a pas de délai de garde : un capteur bloqué
  sur « détecté » maintient les lumières allumées indéfiniment. C'est
  volontaire — le capteur est alors le problème à traiter — mais l'*entité de
  blocage* permet de reprendre la main sans désactiver l'automatisation.

---

## Éclairage extérieur sur détection de personne

`eclairage_sonnette.yaml` — à instancier **une fois par entrée** (porte,
portail…).

### Fonctionnement

1. Un capteur « personne » de la sonnette reste à « détecté » pendant la
   **durée de présence minimale** (3 s par défaut).
2. S'il fait nuit (soleil sous l'élévation choisie), qu'aucune entité de
   blocage n'est active, qu'un capteur de confirmation éventuel est actif, que
   la lumière ne vient pas de s'éteindre et qu'elle n'est pas déjà allumée à
   la main, la lumière s'allume.
3. L'automatisation attend que tous les capteurs de maintien soient retombés,
   puis décompte le délai. Un mouvement pendant le décompte le remet à zéro ;
   une nouvelle détection de personne relance le cycle (`mode: restart`).
4. À l'extinction, seules les lumières qui portent encore la luminosité et la
   température appliquées par l'automatisation sont éteintes.

### Filtrer les passants

Quatre leviers, du plus efficace au moins efficace :

1. **Zone de détection** dans l'application de la sonnette (Reolink, UniFi
   Protect, Ring, Netatmo…) : limiter la détection au perron et exclure le
   trottoir. C'est le filtre principal ; Home Assistant ne voit que le résultat.
2. **Capteur « personne »** plutôt que « mouvement » : ignore voitures, chats
   et ombres.
3. **Capteurs de confirmation** : un second capteur doit être actif au même
   moment — détecteur PIR sur le perron, capteur « personne » distinct,
   contact de portail. Utile si la sonnette n'expose qu'un capteur de
   mouvement et que la durée minimale ne suffit pas : c'est alors le seul
   filtre côté Home Assistant contre les phares, la pluie et les insectes en
   vision nocturne.
4. **Durée de présence minimale** : un passant traverse le champ en 1 à 3 s,
   un visiteur qui s'approche de la porte y reste plus longtemps. Augmenter si
   des passants déclenchent encore, la diminuer si l'allumage semble tardif.

> La durée doit **dépasser la durée d'activité minimale du capteur**, sinon
> elle ne filtre rien. Exemple mesuré sur une sonnette Aqara : le capteur de
> mouvement reste à « détecté » 5 s au minimum, même pour un mouvement bref,
> et 14 s pour une personne qui s'attarde. Le défaut de 3 s laisse donc tout
> passer ; 8 s écarte les passages brefs. Relever ces durées dans
> l'historique du capteur.
>
> Si le capteur personne de la sonnette retombe très vite (impulsion de
> quelques secondes), la durée minimale peut empêcher tout allumage : la
> mettre à 0 et s'appuyer uniquement sur la zone de détection.

### Fausse détection à l'extinction

Une sonnette à caméra voit l'extinction de la lumière comme un mouvement :
l'image change brusquement et la caméra bascule en vision nocturne
infrarouge. Sans précaution, la lumière se rallume, s'éteint après le délai,
se rallume… en boucle. La fausse détection n'est pas immédiate : sur une
sonnette Aqara, elle est arrivée **25 à 53 s** après l'extinction.

Une détection dont le **début** tombe dans le *délai de garde* (90 s par
défaut) qui suit le passage d'une lumière à « off » est donc ignorée, ainsi
qu'une détection qui commence pendant le fondu d'extinction. C'est le début de
la détection qui compte, pas la fin de la durée de présence minimale.

Le délai doit **dépasser l'écart le plus long entre une extinction et la
fausse détection qui suit**, avec une marge. Pour le mesurer, comparer le
journal de la lumière (extinctions) à l'historique du capteur ; un rallumage
par l'automatisation peu après chaque extinction signe la boucle. La
contrepartie est qu'un visiteur arrivant dans ce délai ne rallume pas la
lumière.

> Dans le journal, un bref « allumé » puis « éteint » quelques secondes après
> une extinction, attribué à l'automatisation, peut venir du pont Hue qui
> renvoie un état intermédiaire après le fondu. Si la trace correspondante
> s'arrête sur la condition d'allumage manuel, rien n'a été rallumé.

### Allumage manuel

- Lumière allumée à la main avant toute détection : l'automatisation ne fait
  rien, ni allumage ni extinction.
- Lumière modifiée pendant un cycle (luminosité ou couleur via l'appli Hue,
  scène) : une nouvelle détection ne l'écrase pas, et elle n'est pas éteinte
  à la fin du cycle.
- Lumière éteinte à la main pendant un cycle : une nouvelle détection la
  rallume.

Deux mécanismes, **sans helper à créer** :

- l'allumage hors cycle est reconnu par l'attribut `current` de
  l'automatisation au moment du déclenchement : une lumière allumée alors
  qu'aucun cycle n'est en cours est considérée comme manuelle ;
- pendant un cycle, une lumière est considérée comme pilotée par
  l'automatisation tant que sa luminosité (±3 sur 255) et sa température de
  couleur (±100 K) sont celles demandées. Un attribut que la lampe ne
  fournit pas (température de couleur sur une lampe en mode couleur, par
  exemple) n'est pas vérifié. Une couleur RVB, ou un retour manuel exactement
  au même réglage, ne se distinguent donc pas d'un allumage automatique.

### Durée d'allumage maximale

Un cycle interrompu en cours de route (redémarrage ou rechargement de Home
Assistant, erreur dans l'exécution) laisse la lumière allumée ; les détections
suivantes la prennent alors pour un allumage manuel et n'y touchent plus. Elle
peut rester allumée toute la nuit.

La *durée d'allumage maximale* est le filet de sécurité : une lumière allumée
sans interruption pendant cette durée est éteinte, **quelle qu'en soit la
raison**, allumage manuel compris. Elle est désactivée par défaut (0) pour
respecter les allumages manuels ; une valeur de 30 min convient à un éclairage
d'entrée. Un cycle normal dure le délai d'extinction plus quelques minutes :
garder une marge pour ne pas couper un cycle prolongé par du passage.

### Options

| Option | Défaut | Rôle |
| --- | --- | --- |
| Capteurs de détection de personne | — | Déclenchent l'allumage. |
| Durée de présence minimale | 3 s | Filtre les passants. Doit dépasser la durée d'activité minimale du capteur. 0 = immédiat. |
| Capteurs de maintien | capteurs personne | Prolongent l'éclairage. Ex. : capteur de mouvement de la sonnette. |
| Capteurs de confirmation | — | Si renseignés, l'un d'eux doit être actif pour allumer. |
| Délai avant extinction | 3 min | Décompté une fois tous les capteurs de maintien retombés : s'ajoute au temps de maintien du capteur. |
| Élévation solaire maximale | 0° | 0° = coucher du soleil, -6° = nuit noire ; 90 = toujours. |
| Luminosité | 100 % | |
| Température de couleur | 2700 K | **0 = ne pas envoyer.** |
| Durée de transition | 1 s | |
| Délai de garde après extinction | 90 s | Ignore la fausse détection provoquée par l'extinction. Doit dépasser l'écart extinction → fausse détection. 0 = désactivé. |
| Durée d'allumage maximale | 0 (désactivé) | Éteint toute lumière allumée depuis plus longtemps, manuelle comprise. 30 min conseillé. |
| Entités de blocage | — | Tant qu'une est à `on`, rien ne se passe. |

### Notes

- Les capteurs de maintien peuvent inclure le **mouvement** de la sonnette,
  plus sensible : un passant prolonge alors une lumière déjà allumée, mais ne
  l'allume jamais.
- La condition de nuit n'est pas réévaluée pendant un cycle : une détection au
  lever du soleil prolonge l'éclairage au lieu de l'abandonner allumé.
- Un redémarrage de Home Assistant pendant un cycle le perd : la lumière reste
  allumée et sera considérée comme allumée à la main. L'éteindre une fois
  suffit à rétablir le fonctionnement ; la durée d'allumage maximale le fait
  automatiquement.
- Au démarrage de Home Assistant, toutes les lumières prennent l'heure de
  démarrage comme dernier changement : une détection dans le délai de garde
  qui suit est ignorée.
- Seul un passage **off → on** déclenche : un capteur qui revient
  d'« indisponible » directement à « on » (reconnexion de la sonnette,
  redémarrage de Home Assistant) est ignoré.
- Sonnettes sans `binary_sensor` (Google Nest notamment, qui n'expose que des
  événements) : créer un capteur binaire template déclenché par l'événement,
  avec `auto_off`, et le passer en entrée.

---

## Décorations de Noël selon les horaires et la présence

`decorations_noel.yaml` : à instancier **une fois par groupe de décorations**
partageant les mêmes horaires.

### Fonctionnement

À chaque déclenchement, l'automatisation calcule l'état voulu puis allume ou
éteint les décorations qui ne sont pas dans cet état :

- **allumées** pendant la plage du jour (semaine : 17:00 → 22:00, samedi et
  dimanche : 09:00 → minuit par défaut) **si quelqu'un est à la maison** ;
- **allumées sans condition de présence** le jour spécial (24 décembre par
  défaut) à partir de 09:00, et jusqu'au lendemain 12:00 ;
- **éteintes** le reste du temps.

Elle se déclenche aux heures de début et de fin, à chaque changement d'état
des entités de présence, au démarrage de Home Assistant et au rechargement
des automatisations. Un départ pendant la plage éteint donc les décorations,
un retour pendant la plage les rallume. Aucun état n'est mémorisé : un
déclenchement manqué est rattrapé au suivant.

### Options

| Option | Défaut | Rôle |
| --- | --- | --- |
| Décorations | (requis) | Interrupteurs, prises ou lumières. |
| Entités de présence | `zone.home` | Présent si une entité est à `home` ou `on`, ou si une zone compte au moins une personne. |
| Début / fin en semaine | 17:00 → 22:00 | Du lundi au vendredi. |
| Début / fin le week-end | 09:00 → 00:00 | Samedi et dimanche. |
| Jour spécial | 24 / 12 | Jour du mois et mois. |
| Allumage le jour spécial | 09:00 | Sans condition de présence. |
| Extinction le lendemain | 12:00 | Les règles habituelles reprennent ensuite. 00:00 = extinction à minuit le jour spécial. |

Une heure de fin inférieure ou égale à l'heure de début fait passer la plage
après minuit : 00:00 signifie « jusqu'à minuit ».

### Limites

- Une intervention manuelle tient jusqu'au déclenchement suivant : un sapin
  éteint à la main pendant la plage est rallumé au prochain changement de
  présence (une personne qui part alors qu'une autre reste, par exemple), un
  sapin allumé à la main hors plage est éteint à la prochaine heure de fin ou
  au prochain changement de présence.
- Les jours fériés suivent la règle de leur jour de la semaine.
- Une perte de géolocalisation brève (personne vue absente quelques minutes)
  éteint puis rallume les décorations : c'est le comportement demandé au
  départ et au retour.
- Hors saison, désactiver l'automatisation si la prise sert à autre chose.
