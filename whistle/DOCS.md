# Whistle

Speech-to-text for Assist using [Cactus Whistle](https://huggingface.co/Cactus-Compute/whistle), a
16.9 MB model that runs on the CPU. Languages: English, German, French, Spanish, Italian, Dutch
and Polish.

The app favours the words you actually say: the names (or aliases) of the entities exposed to
Assist, your area names, and common command words for the chosen language. It reads them from
Home Assistant on start and refreshes them periodically.

## Setup

1. Install and start the app. The first start downloads the engine and the model (a few tens of
   MB), so it takes a little longer.
2. Home Assistant discovers it: go to **Settings → Devices & services** and add the discovered
   **Wyoming Protocol** integration.
3. In **Settings → Voice assistants**, open your assistant and pick **whistle** as
   speech-to-text.

## Getting better results

- **Expose only what you talk to.** Every exposed entity adds keywords. Technical names
  ("Doorbell Chime Active", "Moving Target") can pull a transcription the wrong way, especially in
  a language other than English.
- **Add aliases in the language you speak.** When an entity has aliases, they are used instead of
  its name.
- **Use "Extra keywords"** for words that aren't entity names, like shopping list items.
- Whistle can produce text from music or background noise. A wake word in front of the
  microphone helps.

## Options

| Option | Default | |
| --- | --- | --- |
| Language | `en` | Default language when the pipeline doesn't send a supported one |
| Extra keywords | | Comma-separated words always favoured |
| Maximum keywords | `200` | Cap on the keyword list |
| Refresh interval | `3600` | Seconds between keyword refreshes (0 = only at start) |
| Save recordings | off | Save audio + transcript of each request to `/share/whistle/recordings` |
| Recordings to keep | `500` | Newest recordings kept (0 = no limit) |
| Debug logging | off | |

Saved recordings contain whatever was said near your microphones. Leave the option off unless you
are checking transcriptions.

Usage telemetry of the engine (cactus-compute) and Hugging Face is turned off.
