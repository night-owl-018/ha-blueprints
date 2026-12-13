# Home Assistant Blueprints

## Universal Notification

One template for every alert in the house. Pick the entities to watch, pick who gets told (phones, Alexa, HA voice speakers), and set the options.

[![Import blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fnight-owl-018%2Fha-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Funiversal_notification.yaml)

### Features
- Any entity, with optional "changes to", "changes from", and number above/below thresholds
- Message placeholders: `{{ name }}`, `{{ state }}`, `{{ value }}`, `{{ previous }}`, `{{ area }}`, `{{ time }}`
- Phones with Normal, Time sensitive, or Critical priority, camera snapshot, tap action
- Alexa (announce or speak) and HA voice speakers
- On/off toggle, system ready wait, presence, "only if" entity state
- Quiet hours (speakers only or skip everything), cooldown
- Snooze button on the phone alert

### Install manually
Copy `blueprints/automation/universal_notification.yaml` to
`/config/blueprints/automation/night-owl-018/universal_notification.yaml`,
then reload automations.

### Requirements
Home Assistant 2024.6 or newer.
