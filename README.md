# Garage Door Contact Monitor v5

Requires Home Assistant 2024.10 or later. Supports three contact events (open, closed, left open), one Discord webhook with separate messages, repeat counts (0 means unlimited), seconds between repeats, TTS and native media selection.

## Install from GitHub

Upload this repository's contents to GitHub. In Home Assistant, go to Settings > Automations & Scenes > Blueprints > Import Blueprint and paste the GitHub file URL for `blueprints/automation/custom/garage_door_contact_monitor.yaml`. Alternatively copy that file into the matching directory under `/config`.

## Install Discord support (required for webhook delivery)

Copy `packages/garage_door_discord.yaml` into `/config/packages/garage_door_discord.yaml`.

If packages are not already enabled, merge this into `/config/configuration.yaml` (do not duplicate an existing `homeassistant:` key):

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Alternatively merge the contents of the package directly into configuration.yaml under the existing `rest_command:` key if present. Use one method only. Check configuration and restart Home Assistant. Verify `rest_command.device_alert_discord` exists in Developer Tools > Actions.

## Configure

Create an automation from the blueprint. Select your contact binary sensor, delay, Discord URL, speakers and optional TTS provider. Expand each event section to configure notifications, sound type, messages and repeat count/interval. Use the media selector for saved audio. Install Google Cast and a TTS provider separately if needed. Disable earlier versions to avoid duplicates.

Webhook URLs contain credentials. Never commit a real URL, automation trace or configured automation containing it to a public repository. Rotate exposed URLs.

The open-duration timer resets when automations are reloaded or Home Assistant restarts. Open and overdue event loops can overlap if both are configured to repeat. Audio playback may interrupt previous audio if repeat intervals are too short. The blueprint has not been tested on a live Home Assistant instance.
