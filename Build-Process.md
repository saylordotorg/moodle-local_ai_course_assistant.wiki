# Build Process

## JavaScript Build

Moodle serves `amd/build/*.min.js`, NOT the source files in `amd/src/`. Changes to source files have no effect until rebuilt.

### Rebuild All JS Modules

Requires [terser](https://github.com/terser/terser) (`npm install -g terser`).

```bash
BASE="/path/to/ai_course_assistant"
for f in chat ui quiz speech repository sse_client markdown audio_player realtime; do
  terser "$BASE/amd/src/${f}.js" --compress --mangle \
    --source-map "url=${f}.min.js.map" \
    -o "$BASE/amd/build/${f}.min.js"
done
```

### Rebuild a Single Module

To save time, rebuild only the file you changed:

```bash
terser amd/src/chat.js --compress --mangle \
  --source-map "url=chat.min.js.map" \
  -o amd/build/chat.min.js
```

## Build Zip for Distribution

```bash
cd /path/to/parent/directory
bash ai_course_assistant/create_fixed_zip.sh
```

This creates `ai_course_assistant.zip` in the parent directory, ready for upload to Moodle or GitHub releases.

## Deploy to Local Moodle

```bash
# Copy files
rsync -a --exclude=.git \
  /path/to/ai_course_assistant/ \
  /path/to/moodle/local/ai_course_assistant/

# Always purge caches after deploy
php /path/to/moodle/admin/cli/purge_caches.php
```

**Important**: Always purge Moodle caches after deploying. Without this, Moodle may serve stale JS, CSS, and templates.

## AMD Module List

| Module | Source | Build |
|--------|--------|-------|
| chat | `amd/src/chat.js` | `amd/build/chat.min.js` |
| ui | `amd/src/ui.js` | `amd/build/ui.min.js` |
| quiz | `amd/src/quiz.js` | `amd/build/quiz.min.js` |
| speech | `amd/src/speech.js` | `amd/build/speech.min.js` |
| repository | `amd/src/repository.js` | `amd/build/repository.min.js` |
| sse_client | `amd/src/sse_client.js` | `amd/build/sse_client.min.js` |
| markdown | `amd/src/markdown.js` | `amd/build/markdown.min.js` |
| audio_player | `amd/src/audio_player.js` | `amd/build/audio_player.min.js` |
| realtime | `amd/src/realtime.js` | `amd/build/realtime.min.js` |
