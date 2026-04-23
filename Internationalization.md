# Internationalization

The plugin supports 46 languages for both the UI and speech (STT/TTS).

## UI Languages (46)

Language files are in `lang/` with Moodle's standard string system.

| Code | Language | | Code | Language |
|------|----------|-|------|----------|
| en | English | | ne | Nepali |
| ar | Arabic | | nb | Norwegian (Bokmål) |
| am | Amharic | | om | Oromo |
| bg | Bulgarian | | pa | Punjabi |
| bm | Bambara | | pl | Polish |
| bn | Bengali | | pt_br | Portuguese (Brazil) |
| cs | Czech | | ro | Romanian |
| da | Danish | | ru | Russian |
| de | German | | sk | Slovak |
| el | Greek | | so | Somali |
| es | Spanish | | sv | Swedish |
| fi | Finnish | | sw | Swahili |
| fr | French | | ta | Tamil |
| ha | Hausa | | th | Thai |
| he | Hebrew | | tl | Tagalog |
| hi | Hindi | | tr | Turkish |
| hu | Hungarian | | uk | Ukrainian |
| id | Indonesian | | vi | Vietnamese |
| ig | Igbo | | wo | Wolof |
| it | Italian | | yo | Yoruba |
| ja | Japanese | | zh_cn | Chinese (Simplified) |
| ko | Korean | | zu | Zulu |
| ms | Malay | | | |

## Voice Languages (46)

STT and TTS support 46 languages via the `SUPPORTED_LANGS` mapping in `amd/src/speech.js`. All UI languages have full voice support.

Four translation layers are maintained at 46 languages:
1. **UI lang files** (`lang/*/local_ai_course_assistant.php`) — all interface strings
2. **SUPPORTED_LANGS** (`amd/src/speech.js`) — BCP 47 mappings for Web Speech API
3. **STARTER_LABELS** (`amd/src/speech.js`) — conversation starter button translations
4. **STARTER_PROMPTS** (`amd/src/speech.js`) — translated AI prompts sent when starter buttons are clicked

## How Language Detection Works

1. Moodle's current language setting (`$CFG->lang` or user preference) is passed to the widget
2. `speech.js` maps the Moodle language code to the appropriate BCP 47 code for Web Speech API
3. The AI system prompt includes multilingual instructions from `context_builder.php::get_multilingual_instructions()`, which maps ISO 639 1 codes to language names
4. The AI responds in the detected language

## JS String Substitution

Moodle's string cache returns raw `{$a}` placeholders. In JavaScript, always use `.replace('{$a}', value)` rather than relying on `Str.get_string()` third argument substitution.
