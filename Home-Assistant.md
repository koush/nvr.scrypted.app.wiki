# Scrypted NVR and the Home Assistant Addon

https://github.com/koush/nvr.scrypted.app/assets/73924/3f6e7624-68d4-4c05-9709-344b4d654bc0

## Cards

Scrypted NVR provides Home Assistant cards that feature low latency playback and two way audio. Within the Scrypted NVR UI, open a camera's settings and click `Integrate` to get the Home Assistant card URL.

Example:

```
/local/scrypted_card.html?id=SCRYPTED_CAMERA_ID]&accessToken=HA_LONG_LIVED_ACCESS_TOKEN
```

The path will need to be filled in with a long lived access token from Home Assistant.

The above card will show a static image, which will play the live stream when clicked. To autoplay video, use the `live` query parameter:

```
/local/scrypted_card.html?id=SCRYPTED_CAMERA_ID&accessToken=HA_LONG_LIVED_ACCESS_TOKEN&live=true
```

## Notifications

Activity notifications can be sent from Scrypted to the Home Assistant App. The Home Assistant plugin is automatically installed in Scrypted. All `notify` services from Home Assistant will be synced. Each `notify` service can be assigned to a `Scrypted NVR User`. The notifications received by that Home Assistant App can be configured once assigned to a user.

<img width="600" alt="image" src="https://github.com/koush/nvr.scrypted.app/assets/73924/0568f8eb-19ba-4395-823c-793f2cc78ee7">


Scrypted NVR notification clicks will be sent to the Lovelace URL `/lovelace/scrypted-nvr-[camera-id]` where `camera-id` is the numeric `id` (visible in the browser URL) of the camera.

Home Assistant users can create a Lovelace url that contains that camera.

There is currently no way for Home Assistant notifications to deep link into addons.
