# Self Update

The plugin includes a built in mechanism for checking and installing updates directly from the Moodle admin interface.

## How It Works

1. **Check**: The plugin queries the GitHub Releases API for the latest release
2. **Compare**: Uses `version_compare()` to compare the installed release tag against the latest
3. **Download**: Downloads the release zip from GitHub
4. **Install**: Performs an atomic directory swap with automatic backup and rollback on failure

## Admin Page

Access via **Site Administration > Plugins > Local plugins > AI Course Assistant > Plugin Updates** or the link in the main settings page.

The page shows:
- Current installed version
- Latest available version from GitHub
- Release notes for the latest version
- Status indicator (up to date or update available)
- One click install button with confirmation dialog

## Security

- Only URLs from `github.com`, `api.github.com`, and `codeload.github.com` are allowed
- A GitHub personal access token can be configured for private repositories
- The update process creates a backup of the current plugin directory before replacing
- If installation fails, the backup is automatically restored

## Configuration

| Setting | Location | Description |
|---------|----------|-------------|
| GitHub Token | Global settings > Plugin Updates | Personal access token for private repo access (optional for public repos) |

## Technical Details

- Implementation: `classes/plugin_updater.php`
- Admin page: `update_admin.php`
- Methods: `check_for_update()`, `download_release()`, `install_update()`, `get_current_version()`
- The `find_plugin_root()` method handles GitHub's nested zipball directory structure (e.g. `owner-repo-hash/`)
- Atomic swap uses PHP's `rename()` for reliability
