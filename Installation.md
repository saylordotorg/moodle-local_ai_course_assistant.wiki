# Installation

## Requirements

- Moodle 4.5 or later (version 2024100700+)
- PHP 8.1 or later
- At least one AI provider API key

## Install via Moodle Admin

1. Download the latest release zip from [GitHub Releases](https://github.com/saylordotorg/moodle-local_ai_course_assistant/releases)
2. In Moodle, go to **Site Administration > Plugins > Install plugins**
3. Upload the zip file and follow the prompts
4. Complete the database upgrade when prompted
5. Configure the plugin under **Site Administration > Plugins > Local plugins > AI Course Assistant** (direct URL: `https://<your-moodle-site>/admin/category.php?category=local_ai_course_assistant`)

## Install via Command Line

```bash
# Extract to Moodle's local directory
unzip ai_course_assistant.zip -d /path/to/moodle/local/

# Run the upgrade
php /path/to/moodle/admin/cli/upgrade.php

# Purge caches
php /path/to/moodle/admin/cli/purge_caches.php
```

## Initial Configuration

After installation, configure these essential settings:

1. **Enable the plugin**: Site Administration > Plugins > Local plugins > AI Course Assistant > Enable
2. **Set AI provider**: Choose your provider (Claude, OpenAI, DeepSeek, Ollama, Minimax, or Custom)
3. **Enter API key**: Your provider's API key
4. **Select model**: Choose the AI model to use
5. **Save and test**: Visit any course page to verify the chat widget appears

See [Admin Settings](Admin-Settings) for the full configuration reference.

## Updating

The plugin includes a built in self update mechanism. See [Self Update](Self-Update) for details.

You can also update manually by uploading a new zip through the Moodle plugin installer.
