# 🛠️ Troubleshooting & Fixes

## Add-on fails to install
- Use the latest release from GitHub or the Kodi repository.
- Ensure the zip contains a `plugin.video.nlziet` folder.
- Enable "Unknown sources" in Kodi.

## Streams not playing / DRM errors
- Enable `inputstream.adaptive`.
- Check your NLZiet subscription.
- Restart Kodi after changing settings.

## Login issues
- Double-check credentials.
- Complete any 2FA/browser flow if prompted.

## Add-on not showing after install
- Restart Kodi.
- Check Kodi logs for errors.

## `NameError: name 'PY' is not defined`
- Stale `service.py` from an older release. **Clean install:** uninstall, then install v2.0.1+ fresh.

## Library not populating
- Wait ~2 minutes after startup.
- Run **Diagnostics**.
- Verify source has content type + scraper in Kodi's file manager.

## Getting help
Open an issue on [GitHub](https://github.com/Nigel1992/NLZiet-Kodi-Addon/issues) with Kodi version, device and a debug log. Join our [Discord](https://discord.gg/UbPRh74PzV).