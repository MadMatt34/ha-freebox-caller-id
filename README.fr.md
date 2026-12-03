# Freebox Caller ID - Intégration pour Home Assistant

[![Latest Release](https://img.shields.io/github/v/release/MadMatt34/ha-freebox-caller-id?color=green)](https://github.com/MadMatt34/ha-freebox-caller-id/releases)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Custom%20Component-blue.svg)](https://www.home-assistant.io/)
[![Quality scale](https://img.shields.io/badge/Quality%20scale-silver-silver)](https://www.home-assistant.io/docs/quality_scale/#-silver)
[![HACS](https://img.shields.io/badge/HACS-Default-blue)](https://github.com/hacs/default)
![Installs](https://img.shields.io/badge/dynamic/json?label=Installations&cacheSeconds=15600&url=https://analytics.home-assistant.io/custom_integrations.json&query=$.freebox_caller_id.total)
\
[![HACS Check](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/hacs.yml/badge.svg)](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/hacs.yml)
[![Hassfest Check](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/hassfest.yml/badge.svg)](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/hassfest.yml)
[![Tests](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/tests.yml/badge.svg)](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/tests.yml)
[![Coverage](https://img.shields.io/badge/coverage-%3E95%25-brightgreen)](https://github.com/MadMatt34/ha-freebox-caller-id/actions/workflows/tests.yml)

![Freebox Caller ID for Home Assistant](docs/logo.png)

[❗ README in ENGLISH 🇬🇧 ❗](README.md)

**Freebox Caller ID** est une intégration personnalisée pour Home Assistant permettant de détecter **en temps réel** les appels téléphoniques entrants sur la ligne fixe de votre [Freebox](https://www.free.fr/freebox), sans ajout de matériel supplémentaire.

---

## ⚡ Fonctionnalités principales

Par défaut, l'[API Freebox OS](https://dev.freebox.fr/sdk/os/) n'émet aucun push lorsqu'un téléphone sonne. Cependant, la Freebox inscrit immédiatement l'appel entrant dans son registre (`/api/v4/call/log/`) dès la première sonnerie avec une durée égale à `0`. L'intégration effectue un scan HTTP rapide et asynchrone (polling toutes les 2 secondes par défaut).

- Déclenche un **événement natif** (`freebox_incoming_call`) dès le premier signal de sonnerie.
- Le **nom de l'appelant** est résolu à partir du répertoire de votre Freebox.
- Active un **capteur binaire** (`binary_sensor.freebox_phone_sonnerie`) pendant toute la durée où le téléphone sonne, avec les informations de l'appelant.
- Conserve les données de l'appelant dans un **capteur dédié** (`sensor.freebox_phone_dernier_appel`), et l'historique des 10 derniers appels.
- Met à disposition deux actions permettant de **rechercher des contacts** enregistrés dans le répertoire de votre Freebox (`freebox_caller_id.contact_by_number` et `freebox_caller_id.contact_by_name`).
- Fonctionne en **local**, sans cloud.
- **Détecte automatiquement** l'adresse IP/Hôte de la Freebox (zeroconf).
- Gère de manière transparente les redémarrages de la Freebox.

---

## 🔌 Modèles supportés

La box doit s'exécuter avec **Freebox OS** ; donc l'intégration devrait fonctionner avec différents modèles de ce type.

Modèles de Freebox testés et validés :

| Nom | Modèle | Firmware |
| --- | --- | --- |
| Freebox Delta | fbxgw7r | 4.13.1 |

> [!NOTE]
> N'hésitez pas à m'informer du modèle que vous utilisez, que ça fonctionne ou non : [ouvrir un suivi sur GitHub](https://github.com/MadMatt34/ha-freebox-caller-id/issues/new).

<!-- ha-marketplace:exclude-start -->
---

## 🧩 Installation

### Option 1 : Installation via Marketplace (📌 recommandée)

1. Ouvrir l'intégration **Freebox Caller ID** dans **Marketplace** dans Home Assistant\
    [![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=MadMatt34&repository=ha-freebox-caller-id)
2. Cliquer sur **Installer**, puis suivre les étapes de Configuration de l'Intégration.

### Option 2 : Installation manuelle

1. Télécharger la dernière **Release** de ce dépôt.
2. Copier le dossier `freebox_caller_id` dans `/config/custom_components/`.
3. Redémarrer Home Assistant pour faire détecter la nouvelle intégration.
4. Après le redémarrage, aller dans **Paramètres → Appareils et services**.\
   [![Open your Home Assistant instance and start setting up a new integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=freebox_caller_id)
5. Cliquer sur **Ajouter une intégration** *(en bas à droite)*.
6. Rechercher **Freebox Caller ID** et le sélectionner, puis suivre les étapes de Configuration de l'Intégration.

<!-- ha-marketplace:exclude-end -->
---

## 🚀 Configuration de l'intégration

L'installation se fait **100 % via l'interface graphique** de Home Assistant.

### Étape 1 : Ajout de la Freebox dans l'intégration

1. Laisser l'adresse IP/hôte détectée ou par défaut (`mafreebox.freebox.fr`) et valider.

### Étape 2 : Validation physique sur le Freebox Server

1. L'assistant vous demande d'accorder l'autorisation.
2. Rendez-vous devant votre boîtier **Freebox Server** (physiquement).
3. Appuyez sur la **flèche de droite** (ou la touche de validation) sur l'écran tactile du boîtier pour accepter la demande **HA CallerID**.
4. Revenez sur Home Assistant et cliquez sur **Soumettre**.

### Étape 3 : Autorisation dans l'interface Freebox OS

1. Se connecter sur votre espace Freebox OS : [http://mafreebox.freebox.fr](http://mafreebox.freebox.fr).
2. Aller dans **Paramètres de la Freebox → Gestion des accès → Applications**.
3. Cliquer sur la ligne **HA CallerID**.
4. Cocher les cases **Accès au journal d'appels** et **Accès au carnet d'adresses**.
5. Enregistrer.

---

## 🔧 Reconfiguration

Vous pouvez reconfigurer l'adresse de la Freebox address à tout moment :

1. Aller dans **Paramètres → Appareils et services → Freebox Caller ID**.\
    [![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=freebox_caller_id)
2. Sélectionner le menu ⋮ *(trois points)* de l'appareil. Puis, choisir **Reconfigurer**.
3. Entrer la **nouvelle adresse** IP/Hôte de la Freebox.
4. Valider. L'intégration se rechargera automatiquement.

---

## ⚙️ Modification des paramètres

Vous pouvez ajuster certains paramètres à tout moment :

1. Aller dans **Paramètres → Appareils et services → Freebox Caller ID**.\
    [![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=freebox_caller_id)
2. Cliquer sur le bouton **Configurer** (roue crantée).
3. Modifier les paramètres :
   - Intervalle de vérification : **Fréquence de scan** (entre 1 et 60 secondes, 2s recommandé et par défaut)
   - Durée de sonnerie active : **Durée maximale de la sonnerie** (entre 1 et 180 secondes, 45s par défaut)
4. Valider. L'intégration se rechargera automatiquement.

---

## 📦 Événements, Entités, et Actions

### 📡 Événement Home Assistant : `freebox_incoming_call`

Émis instantanément à l'arrivée de la première sonnerie d'un nouvel appel.

**Données transmises dans `trigger.event.data` :**

- `id` : Identifiant unique de l'appel Freebox.
- `number` : Numéro de téléphone de l'appelant.
- `name` : Nom de l'appelant (s'il est présent dans le répertoire Freebox) ou `"Inconnu"`.
- `type` : Type d'appel (`missed`, `accepted`, etc.).
- `datetime` : Horodatage UNIX / timestamp.

---

### 🔘 Capteur binaire : `binary_sensor.freebox_phone_sonnerie`

- **Device Class** : `sound`
- **État** :
  - `on` : Pendant que le téléphone sonne.
  - `off` : Quand décroché ou après un délai d'attente maximum de 45s.
- **Attributs enrichis :**
  - `caller_name` : Nom du correspondant.
  - `caller_number` : Numéro de téléphone.
  - `call_datetime` : Horodatage de l'appel.
  - `call_type` : Type d'appel.

---

### 📊 Capteur : `sensor.freebox_phone_dernier_appel`

- **État** : Nom ou numéro du dernier appelant enregistré.
- **Attributs enrichis :** Liste des 10 derniers appels avec les informations suivantes
  - `number` : Numéro du correspondant.
  - `name` : Nom associé dans le répertoire.
  - `type` : Type de l'appel.
  - `duration` : Durée de communication en secondes.
  - `timestamp` : Date/Heure de réception.

---

### 📇 Actions de recherche de contacts

- **Recherche par numéro de téléphone** `freebox_caller_id.contact_by_number`

La recherche accepte les numéros complets ou partiels et nécessite au moins 3 chiffres.\
Les espaces, les points et les tirets sont supprimés avant la recherche.\
Chaque groupe complet entre parenthèses est supprimé, parenthèses comprises, ainsi que tous les caractères qu'il contient.\
Un + initial est conservé pour les numéros internationaux.

Exemple d'action dans une automatisation ou un script :

```yaml
actions:
  - action: freebox_caller_id.contact_by_number
    data:
      phone_number: "+33 (0)6 12-34.56.78"
    response_variable: recherche_contact
```

- **Recherche par nom de contact** `freebox_caller_id.contact_by_name`

La recherche ne tient pas compte des majuscules et accepte une partie du nom affiché, du prénom, du nom de famille ou du nom de l'entreprise.\
Au moins 3 caractères sont requis.

Exemple d'action dans une automatisation ou un script :

```yaml
actions:
  - action: freebox_caller_id.contact_by_name
    data:
      name: "Alice"
    response_variable: recherche_contact
```

- **Format de la réponse**

Les deux actions retournent un objet contenant une liste matches.\
Chaque contact trouvé peut inclure son identifiant, son nom affiché, son prénom, son nom de famille, son entreprise et ses numéros de téléphone.\
Pour les recherches par numéro, chaque résultat contient également matched_number, qui identifie le numéro enregistré correspondant à la recherche.

Exemple de réponse :

```json
{
  "matches": [
    {
      "id": 1,
      "display_name": "Alice Martin",
      "matched_number": "06 12 34 56 78",
      "numbers": [
        {
          "number": "06 12 34 56 78",
          "type": "mobile"
        }
      ]
    }
  ]
}
```

> [!NOTE]
> Lorsqu'aucun contact ne correspond, ou lorsque la recherche est plus courte que la longueur minimale requise, ou lorsque des caractères non acceptés sont utilisés, la liste matches est vide.

---

## 🤖 Exemples d'automatisations et dashboards

### Exemple 1 : Notification mobile et annonce vocale TTS

Déclenchement instantané à la réception d'un appel :

```yaml
alias: "Freebox - Notification et TTS Appel Entrant"
description: "Notifie sur le smartphone et annonce le nom du correspondant sur l'enceinte du salon"
trigger:
  - platform: event
    event_type: freebox_incoming_call
action:
  # Notification Push Mobile
  - action: notify.notify
    data:
      title: "📞 Appel fixe Freebox"
      message: "Appel entrant de {{ trigger.event.data.name }} ({{ trigger.event.data.number }})"

  # Annonce vocale sur enceinte connectée
  - action: tts.speak
    target:
      entity_id: tts.google_fr_fr
    data:
      media_player_entity_id: media_player.salon_speaker
      message: "Appel téléphonique entrant de {{ trigger.event.data.name }}"
```

---

### Exemple 2 : Pause multimédia automatique et reprise après la sonnerie

Met en pause le lecteur multimédia pendant toute la durée de la sonnerie et reprend la lecture une fois l'appel décroché ou abandonné :

```yaml
alias: "Freebox - Pause Musique / TV sur Sonnerie"
description: "Gère la mise en pause et la reprise des médias pendant qu'un appel sonne"
trigger:
  - platform: state
    entity_id: binary_sensor.freebox_phone_sonnerie
    to: "on"
action:
  # 1. Mise en pause de la TV ou enceinte
  - action: media_player.media_pause
    target:
      entity_id: media_player.salon_tv

  # 2. Attente de la fin de la sonnerie (passage du capteur à 'off')
  - wait_for_trigger:
      - platform: state
        entity_id: binary_sensor.freebox_phone_sonnerie
        to: "off"

  # 3. Reprise de la lecture
  - action: media_player.media_play
    target:
      entity_id: media_player.salon_tv
```

---

### Exemple 3 : Affichage des derniers appels

Une belle carte d'historique sur votre tableau de bord Home Assistant en utilisant une carte Markdown + Card-Mod :

```yaml
type: markdown
content: >
  {%- set calls = state_attr('sensor.freebox_phone_dernier_appel',
  'calls') -%}
  | | Nom | Numéro | Date | Durée |
  
  | :--: | :--- | :--: | :--: | :--: |
  
  {% for call in calls -%}
    | <ha-icon icon="mdi:phone-{{- call.type | replace('accepted', 'incoming') -}}"></ha-icon> | **{{ call.name }}** | <a href="tel:{{ call.number }}">{{ call.number }}</a> | {{ call.timestamp | timestamp_custom("%d/%m %Hh%M") }} | {{ call.duration }}s |
  {% endfor %}
text_only: true
card_mod:
  style:
    ha-markdown $: |
      tr td:not(:first-child) {
        font-size: var(--ha-font-size-s);
      }
      tr td:nth-child(3) {
        font-family: digital;
        white-space: nowrap;
      }
      div {
        overflow-y: scroll !important;
        scrollbar-width: thin;
        height: 180px;
      }
      table {
        width: 100%;
        background: var(--card-background-color);
      }
      table > td {
        white-space: nowrap;
      }
      ha-icon {
        --mdc-icon-size: var(--ha-font-size-xl) !important;
      }
      ha-icon[icon="mdi:phone-missed"] {
        color: var(--error-color);
      }
      ha-icon[icon="mdi:phone-incoming"] {
        color: var(--warning-color);
      }
      ha-icon[icon="mdi:phone-outgoing"] {
        color: var(--success-color);
      }
```

---

### Exemple 4 : Affichage d'un appel entrant

Une belle carte pour apporter un visuel quand le téléphone sonne en utilisant une carte Tuile + Card-Mod :

```yaml
type: tile
entity: binary_sensor.freebox_phone_sonnerie
name: "Sonnerie : Appel entrant"
state_content:
  - caller_name
  - caller_number
tap_action:
  action: none
icon_tap_action:
  action: none
card_mod:
  style: |
    ha-state-icon {
      animation: hithere 0.75s infinite;
      color: var(--pink-color);
    }
    @keyframes hithere {
      30% { transform: scale(1.2); }
      40%, 60% { transform: rotate(-20deg) scale(1.2); }
      50% { transform: rotate(20deg) scale(1.2); }
      70% { transform: rotate(0deg) scale(1.2); }
      100% { transform: scale(1); }
    }
visibility:
  - condition: state
    state: "on"
```

---

## 🛡️ Gestion des indisponibilités

En cas de redémarrage de la Freebox ou de mise à jour du firmware :

- Un avertissement unique est inscrit dans les journaux de Home Assistant lors de la perte de communication.
- Dès le retour en ligne de la Freebox, la session est automatiquement ré-authentifiée et l'intervalle de balayage d'origine est rétabli, sans nécessiter de redémarrage de Home Assistant.

---

## 🏆 Qualité de l'intégration

L'intégration est développée conformément à [Integration Quality Scale](https://contributors.home-assistant.io/core/quality-scale/rules/) de Home Assistant : chaque règle est suivie dans le fichier [quality_scale.yaml](custom_components/freebox_caller_id/quality_scale.yaml), et la CI vérifie systématiquement, à chaque modification, le typage strict, la qualité du code et l'ensemble des tests techniques et fonctionnels.

---

## ⚠️ Limitations and problèmes connus

- L'intégration dépend des APIs de la Freebox.

---

## 🛠️ Dépannage

- Vérifiez que votre Freebox est accessible sur le réseau local
- Assurez-vous que Home Assistant peut communiquer avec la Freebox
- Vérifiez que l'intégration dispose des autorisations nécessaires sur Freebox OS *(voir étape 3 de la configuration)*
- Consultez les logs : **Paramètres → Système → Journaux**\
    [![Open your Home Assistant instance and show your Home Assistant logs.](https://my.home-assistant.io/badges/logs.svg)](https://my.home-assistant.io/redirect/logs/)
- Si nécessaire, [ouvrir un suivi sur GitHub](https://github.com/MadMatt34/ha-freebox-caller-id/issues/new) avec le maximum d'informations pour aider à l'analyse.

> [!NOTE]
> **Diagnostics & Vie privée :**\
> Exportez vos fichiers de diagnostic en toute sécurité lors de l'ouverture d'un ticket sur GitHub ; vos jetons d'accès, identifiants et données personnelles (numéros de téléphone et noms des correspondants) sont automatiquement anonymisés.

---

## 🗑️ Supprimer l'intégration

Pour supprimer l'intégration de Home Assistant

1. Aller dans **Paramètres → Appareils et services** et choisir la carte de l'intégration **Freebox Caller ID**.\
   [![Open your Home Assistant instance and show an integration.](https://my.home-assistant.io/badges/integration.svg)](https://my.home-assistant.io/redirect/integration/?domain=freebox_caller_id)
2. Dans la liste des appareils, pointer l'instance à supprimer.
3. A côté de cette entrée, sélectionner le menu ⋮ avec trois points. Puis, choisir **Supprimer**.

---

## 🌐 Langues prises en charge

🇬🇧 English • 🇫🇷 Français

---

## ❤️ Soutenir ce projet

Vous trouvez cette intégration utile ? Ajoutez une ⭐ au projet sur GitHub !

---

## ⚖️ Licence

Ce projet est sous **Licence MIT** ; voir le fichier [LICENSE](LICENSE) pour les details.

---

### *Avertissement*

*Cette intégration n'est pas officielle. Elle n'est ni affiliée à Free, ni approuvée ou prise en charge par Free.*

### *Crédits*

*Inspiré de [https://github.com/jystervinou/freebox-caller-id](https://github.com/jystervinou/freebox-caller-id) et largement construit avec le support de l'IA*
