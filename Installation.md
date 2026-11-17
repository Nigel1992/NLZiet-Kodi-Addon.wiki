# 📥 Installation

## Prerequisites

- Kodi **19 (Matrix) or newer** (tested on Nexus / Omega / Piers)
- An active **NLZiet** subscription
- `inputstream.adaptive` (DRM playback) — the add-on verifies this automatically
- (Optional) Official Kodi **Trakt** add-on for scrobbling

---

## Option A — via the Kodi repository (recommended, auto-updates)

**Using a URL (no manual download):**

1. In Kodi: **Settings → File manager → Add source**.
2. Enter `https://nigel1992.github.io/kodi-repository/` and name it (e.g. `Nigel1992`).
3. Go to **Add-ons → Install from zip file** → select the source you added → `repository.nigel1992-*.zip`.
4. Go to **Add-ons → Install from repository → Nigel1992 Kodi Repository → Video add-ons → NLZiet → Install**.
5. Kodi now keeps the add-on updated automatically.

**Or download the repo zip directly** from the [Kodi repository releases](https://github.com/Nigel1992/kodi-repository/releases/latest) and install it via **Add-ons → Install from zip file** (enable "Unknown sources" first if prompted).

## Option B — manual zip (no auto-updates)

1. Download the latest release from [GitHub Releases](https://github.com/Nigel1992/NLZiet-Kodi-Addon/releases).
2. In Kodi: **Add-ons → Install from zip file** → select the downloaded zip.

---

## After installing (both options)

1. Open the add-on and log in with your NLZiet account (button **Inloggen**).
2. Install `inputstream.adaptive` if prompted (needed for DRM streams).
3. (Optional) Install and authorize the official Kodi **Trakt** add-on for scrobbling.

On first start the add-on configures itself: library folders, content type and scan. You don't need to set anything up manually.

---

## Updating

- **Repo install:** happens automatically.
- **Manual zip:** repeat the install steps with the latest zip.

> ⚠️ **Clean install recommended when upgrading from 1.6.x:** Kodi does not always fully replace files on an in-place upgrade. If you see `NameError: name 'PY' is not defined` (or other stale-file errors), fully uninstall the add-on first, then install fresh.

## Uninstalling

**Add-ons → My Add-ons → Video add-ons → NLZiet → Uninstall.**