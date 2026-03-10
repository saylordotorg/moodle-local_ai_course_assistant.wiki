# Internationalization

SOLA supports 26 languages for the UI and 43 languages for speech (STT/TTS).

## UI Languages (26)

Language files are in `lang/` with Moodle's standard string system.

| Code | Language |
|------|----------|
| en | English |
| ar | Arabic |
| am | Amharic |
| bm | Bambara |
| bn | Bengali |
| es | Spanish |
| fr | French |
| ha | Hausa |
| hi | Hindi |
| id | Indonesian |
| ig | Igbo |
| ms | Malay |
| ne | Nepali |
| om | Oromo |
| pa | Punjabi |
| pt_br | Portuguese (Brazil) |
| ru | Russian |
| so | Somali |
| sw | Swahili |
| ta | Tamil |
| tl | Tagalog |
| vi | Vietnamese |
| wo | Wolof |
| yo | Yoruba |
| zh_cn | Chinese (Simplified) |
| zu | Zulu |

## Voice Languages (43)

STT and TTS support 43 languages via the `SUPPORTED_LANGS` mapping in `amd/src/speech.js`. This includes all 26 UI languages plus additional languages supported by browser Speech APIs.

Conversation starter button translations for all 43 languages are stored in the `STARTER_LABELS` object in `amd/src/speech.js`.

## How Language Detection Works

1. Moodle's current language setting (`$CFG->lang` or user preference) is passed to the widget
2. `speech.js` maps the Moodle language code to the appropriate BCP 47 code for Web Speech API
3. The AI system prompt includes multilingual instructions from `context_builder.php::get_multilingual_instructions()`, which maps ISO 639 1 codes to language names
4. The AI responds in the detected language

## JS String Substitution

Moodle's string cache returns raw `{$a}` placeholders. In JavaScript, always use `.replace('{$a}', value)` rather than relying on `Str.get_string()` third argument substitution.
