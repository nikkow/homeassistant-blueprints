# Recharge

- [Charge du véhicule électrique en heures creuses](#charge-du-véhicule-électrique-en-heures-creuses) : `charge_heures_creuses.yaml`

---

## Charge du véhicule électrique en heures creuses

`charge_heures_creuses.yaml` : à instancier **une fois par borne**.

Écrit pour une borne pilotée en local par l'intégration
[OCPP](https://github.com/lbbrhzn/ocpp), qui fournit un interrupteur de
charge (`switch.<borne>_charge_control`) et le statut du connecteur
(`sensor.<borne>_status_connector`). Il reprend la charge programmée des
applications de constructeur (Autel Charge, par exemple), qui ne fonctionne
plus quand la borne est reliée à Home Assistant plutôt qu'au cloud.

### Fonctionnement

1. Au **début des heures creuses**, si un véhicule est branché et que la
   charge est autorisée, elle démarre.
2. Un véhicule **branché pendant les heures creuses** commence à charger
   aussitôt. Branché en heures pleines, il attend le début de la plage ; si
   la borne démarre seule au branchement, la charge est arrêtée.
3. À la **fin des heures creuses**, la charge en cours est arrêtée (option
   désactivable : la charge continue alors jusqu'à ce que le véhicule soit
   plein).
4. Une **entité de forçage** à « on » autorise la charge tout de suite, à
   toute heure et quelle que soit la couleur. Repassée à « off » en heures
   pleines, elle arrête la charge.

La charge est autorisée si une entité de forçage est à « on », ou si l'on
est en heures creuses et que la couleur du jour n'est pas exclue. L'état est
recalculé à chaque déclenchement : **aucun helper `input_*` n'est à créer**.

### Heures creuses

- **Entité heures creuses** : prioritaire si elle est renseignée. Heures
  creuses quand elle est à « on ». Avec l'intégration RTE Tempo :
  `binary_sensor.rte_tempo_heures_creuses`. Un `schedule` ou un
  `input_boolean` conviennent aussi.
- Sinon, **une ou deux plages horaires** (22:00 → 06:00 par défaut). Une fin
  inférieure au début passe minuit. Une seconde plage dont le début égale la
  fin est désactivée : c'est le défaut.

### Tempo

Avec `sensor.rte_tempo_couleur_actuelle` comme capteur de couleur, les
couleurs cochées sont exclues de la charge automatique, heures creuses
comprises. Le jour Tempo va de 6 h à 6 h : la nuit qui suit un jour rouge
est facturée au tarif rouge et compte donc comme rouge.

En heures creuses, l'écart entre couleurs est faible (le tarif rouge reste
proche du tarif bleu en heures pleines) : exclure le rouge n'a d'intérêt que
si le véhicule peut attendre une nuit de plus. Le forçage reste possible.

### Charge manuelle

- Une charge démarrée à la main (dashboard, appli) ne déclenche rien : elle
  n'est pas interrompue avant la **fin de la plage suivante**, ni par le début
  d'une plage un jour exclu.
- Une charge arrêtée à la main pendant les heures creuses n'est pas relancée,
  sauf par un nouveau branchement ou un début de plage.

### Options

| Option | Défaut | Rôle |
| --- | --- | --- |
| Interrupteur de charge | requis | `switch.<borne>_charge_control` |
| Statut du connecteur | requis | `sensor.<borne>_status_connector` |
| Entité heures creuses | aucune | Prioritaire sur les plages horaires. |
| Plage | 22:00 → 06:00 | Ignorée si une entité heures creuses est renseignée. |
| Seconde plage | désactivée | Début égal à la fin = désactivée. |
| Capteur de couleur | aucun | État « Bleu », « Blanc » ou « Rouge ». |
| Couleurs sans charge | aucune | Pas de charge automatique ces jours-là. |
| Entités de forçage | aucune | « on » = charge autorisée tout de suite. |
| Arrêter à la fin des heures creuses | activé | Désactivé : la charge va jusqu'au bout. |

### Limites

- Un redémarrage de Home Assistant au moment exact d'un début ou d'une fin de
  plage fait manquer ce changement : il n'est pas rattrapé au démarrage, pour
  ne pas couper une charge lancée à la main.
- Selon les bornes, une charge arrêtée (statut « Finishing ») ne peut pas
  reprendre sans débrancher le câble. Avec deux plages par jour, vérifier
  que la charge redémarre bien au début de la seconde plage.
- Si la borne démarre seule au branchement, la charge dure quelques secondes
  en heures pleines avant d'être arrêtée.
