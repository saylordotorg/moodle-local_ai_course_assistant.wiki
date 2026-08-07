# Internationalization

The plugin supports 46 languages for both the UI and speech (STT/TTS): English plus 45 others.

## UI Languages (46)

Language files are in `lang/` with Moodle's standard string system. One directory per locale, 46 directories in total.

| Code | Language | | Code | Language |
|------|----------|-|------|----------|
| en | English | | nb | Norwegian (Bokmål) |
| am | Amharic | | ne | Nepali |
| ar | Arabic | | nl | Dutch |
| bg | Bulgarian | | om | Oromo |
| bm | Bambara | | pa | Punjabi |
| bn | Bengali | | pl | Polish |
| cs | Czech | | pt_br | Portuguese (Brazil) |
| da | Danish | | ro | Romanian |
| de | German | | ru | Russian |
| el | Greek | | sk | Slovak |
| es | Spanish | | so | Somali |
| fi | Finnish | | sv | Swedish |
| fr | French | | sw | Swahili |
| ha | Hausa | | ta | Tamil |
| he | Hebrew | | th | Thai |
| hi | Hindi | | tl | Tagalog |
| hu | Hungarian | | tr | Turkish |
| id | Indonesian | | uk | Ukrainian |
| ig | Igbo | | vi | Vietnamese |
| it | Italian | | wo | Wolof |
| ja | Japanese | | yo | Yoruba |
| ko | Korean | | zh_cn | Chinese (Simplified) |
| ms | Malay | | zu | Zulu |

`lang/en/local_ai_course_assistant.php` currently defines 1,519 keys, and every one of the 45 non-English locales defines all 1,519.

## Voice and starter layers

STT and TTS support the same 46 languages via the `SUPPORTED_LANGS` mapping in `amd/src/speech.js`. Four translation layers are maintained, but they are not all the same size, and the difference is deliberate:

| Layer | Location | Entries |
|-------|----------|---------|
| UI lang files | `lang/*/local_ai_course_assistant.php` | 46 (en + 45) |
| `SUPPORTED_LANGS` | `amd/src/speech.js` | 46 including `en`; BCP 47 mappings for the Web Speech API |
| `STARTER_LABELS` | `amd/src/speech.js` | 45, no `en` entry |
| `STARTER_PROMPTS` | `amd/src/speech.js` | 46 including `en` |

Two things to know before you "fix" the 45 in that table:

- `STARTER_LABELS` has no `en` key on purpose. `getStarterLabels()` returns `null` for English, and the caller in `chat.js` then keeps the server-rendered text from `lang/en`. Adding an `en` block would duplicate the lang strings, not fill a gap. (The in-file comment above the constant says 46, and the one above `STARTER_PROMPTS` says 26. Both comments are stale; trust the data.)
- `SUPPORTED_LANGS` and the starter maps are keyed by base ISO 639-1 codes, so Brazilian Portuguese is `pt` and Simplified Chinese is `zh`, not the `pt_br` and `zh_cn` used for the `lang/` directory names. `getLang()` truncates the Moodle language code at the first `_` or `-` before looking it up.

## How Language Detection Works

1. Moodle's current language setting (`$CFG->lang` or user preference) is passed to the widget
2. `speech.js` maps the Moodle language code to the appropriate BCP 47 code for Web Speech API
3. The AI system prompt includes multilingual instructions from `context_builder.php::get_multilingual_instructions()`, which maps ISO 639-1 codes to language names
4. The AI responds in the detected language

## The completeness tests, and the gap they left

`tests/lang_completeness_test.php` holds two tests.

**`test_every_referenced_key_is_defined()`** scans every `*.mustache` template for `{{#str}}KEY, local_ai_course_assistant{{/str}}` and every `*.php` file for `get_string('KEY', 'local_ai_course_assistant')`, then asserts each statically-written key exists in `lang/en/local_ai_course_assistant.php`. Dynamically-built keys (`'foo:' . $bar`) are skipped, since resolving them needs runtime context.

That test only ever looks at English. It cannot see a missing *translation*. Because of that blind spot, 8 English strings shipped with no translation in any locale while the docs claimed 46/46 parity, and nothing in the suite noticed.

**`test_translation_parity_has_not_regressed()`** (added in v6.9.5) closes that hole. It takes every key in `lang/en`, walks all 45 non-English locale directories, and fails if a key is absent from any of them unless the key is listed in the `KNOWN_UNTRANSLATED` constant.

`KNOWN_UNTRANSLATED` is currently **empty, and keeping it empty is the intent**. An entry in that list is a deliberate, temporary decision to ship a string untranslated, recorded as debt. It is not the normal way a new string lands. The normal way is: add the English string, translate it into the 45 locales in the same batch, done. If you find yourself adding a key to `KNOWN_UNTRANSLATED` to make the suite green, that is the moment to ask whether the string is really ready to ship.

## A class of rot neither test catches

Both tests are **key-parity** tests. They prove a key exists. They say nothing about whether its content is still correct.

The concrete example from this release: `settings:rerank_candidates_desc` had its English text changed when the rerank candidate-pool default moved from 50 to 20, but all 45 translations were left alone and kept telling admins the default was 50. The key existed in every locale, so both tests passed and the whole suite stayed green. The strings were simply wrong, in 45 languages, in the admin UI.

**There is currently no mechanism that detects a changed English string whose translations were not updated with it.** No content hash, no source-string fingerprint, no staleness marker. Assume nothing will catch this for you.

So: if you change the *meaning* of an English string (not a typo fix, but a default value, a threshold, a renamed setting, a behaviour description), either update the 45 translations in the same change, or write the key down for the next i18n batch. A stale translation is worse than a missing one, because a missing string falls back to English and a stale one confidently lies.

A related signal that is also unreliable: the locale files carry 27 keys that English no longer defines, present in all 45 locales. Harmless at runtime, but it means a raw per-locale string count is not a completeness measure. Compare key sets, not counts.

## Applying a translation batch

`scripts/apply_i18n.py` applies a batch of translations across locales.

```bash
python3 scripts/apply_i18n.py <plugin-root> <batch.json>
```

The batch file is `{locale: {lang_key: translation}}`. For each key the script either replaces the existing `$string['key'] = '...';` line in that locale, or appends it under a batch comment if the key is absent. It is idempotent, so a re-run is safe. Apostrophes and backslashes are escaped for single-quoted PHP. It prints a per-locale count plus a `replaced=/appended=` summary.

`scripts/` is excluded from the plugin zip (see `create_fixed_zip.sh`), so this is maintainer tooling only and ships nothing.

Two practical lessons from the v6.9.5 batch:

1. **Pass translations as JSON through this script, not through a shell heredoc.** Shell quoting mangles apostrophes and non-Latin scripts. A JSON file read by Python has one quoting layer instead of three.
2. **Grep the result for words from the wrong language before committing.** A copy-paste between two locale blocks is invisible in a diff of 400 strings. Spot-check a handful of locales in unrelated scripts (say `ja`, `ar`, `bn`) and read the strings, do not just count lines.

## The v6.9.5 batch

- 8 previously untranslated English keys translated into all 45 non-English locales: `chat:refused`, `rag_cap_blocked`, `settings:rerank_margin_threshold` and `_desc`, `settings:redash_export_window_days` and `_desc`, `settings:redash_allow_deanonymized` and `_desc`.
- 45 stale `settings:rerank_candidates_desc` strings corrected from "default 50" to "default 20".
- 360 new strings in total (8 keys x 45 locales), roughly 65,000 characters.
- `KNOWN_UNTRANSLATED` emptied, and the parity test now stands guard over it.

## JS String Substitution

Moodle's string cache returns raw `{$a}` placeholders. In JavaScript, always use `.replace('{$a}', value)` rather than relying on `Str.get_string()` third argument substitution.
