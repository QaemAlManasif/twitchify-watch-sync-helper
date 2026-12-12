# Set up Twitchify and Watch Sync

> This guide is also on the QaemDev website: **[qaemdev.com/guides/twitchify-setup](https://qaemdev.com/guides/twitchify-setup)**. More guides, the product page and support are at [qaemdev.com/products/twitchify](https://qaemdev.com/products/twitchify).

Twitchify puts Twitch chat, moderation and your stream controls on the XENEON EDGE. Import one file, place the widget and approve a code on twitch.tv: there's no developer console, no Client ID to paste and no background app required.

**Twitchify Watch Sync Helper**, the app in this repo, is only for the optional [Watch Sync](#watch-sync-optional) feature. Everything else in Twitchify works without it.

Widgets you imported before the helper came out may still say **Qaem Hub** in their messages; they mean Twitchify Watch Sync Helper.

## Before you start

> **What you need**
>
> - **A CORSAIR XENEON EDGE.** The touchscreen the widget runs on.
> - **iCUE 5.45 or newer.** Older builds can't load the widget. Update from iCUE's own settings.
> - **A Twitch account.** Any account works. You don't need to be a streamer or a moderator to read chat.
> - **Windows.** iCUE's widget support for the EDGE is Windows only.

## Setup

### Get and import the widget

1. Get `twitchify.icuewidget` from the Elgato Marketplace. Twitchify's [product page](https://qaemdev.com/products/twitchify) links to it.
2. Double-click it. iCUE picks it up and imports it.
3. If nothing happens, open iCUE, go to the **Widgets** panel, use the **+** button and choose the file.

### Place it on your EDGE

Open your EDGE's layout in iCUE and drag **Twitchify** onto it.

1. Pick a size. **M** or **L** suits chat well, and **XL** gives room for the dashboard column beside it.
2. The widget's own settings appear beside the layout, with **Widget type** at the top.
3. Leave the type on **Chosen in the widget** for now. You can change it any time.

### Connect your Twitch account

On the EDGE, tap **Connect Twitch**. A short code appears.

1. Your browser opens `twitch.tv/activate` automatically. If it doesn't, tap **Copy link** and open it on your phone or PC.
2. Sign in to Twitch if you aren't already, and enter the code shown on the EDGE.
3. Approve the permissions. The widget picks up the sign-in on its own within a few seconds.

> **That's it**
>
> Your own channel, every channel you moderate, and the channels you follow that are live all appear in the list. There's nothing else to configure.

> **Why a code and not a password**
>
> Twitchify never sees your Twitch password. You approve on Twitch's own site, and the token it hands back is stored only on your PC.

## One widget, any job

Add Twitchify to the screen more than once and set **Widget type** on each copy in iCUE's settings.

| Widget type | What it shows |
|---|---|
| Everything | Chat plus a dashboard column. Each section can sit in the column, as a strip across the top, or folded into the chat. |
| Chat & controls | The chat on its own, with the moderation tools and the message box. |
| Activity feed | Follows, subs, gifts, cheers and raids as they happen, with filters. |
| Stats | Live status and uptime, viewers, followers, subscribers, chat pace and session totals. |
| Quick actions | Chat modes, Shield Mode, clip, marker, ad break and raid as large touch tiles. |
| Custom | Any embeddable link, the kind you'd use as an OBS browser source. Paste it into **Custom panel link**. |

> **Good to know**
>
> Every copy shares the sign-in, so you only connect once. Switch channel in one and the others follow. Each copy keeps its own text size, set in iCUE's settings for that widget.

> **Three live connections per account**
>
> Twitch allows three live connections per account. Chat and the activity feed need one each, while Quick actions and Stats refresh every 30 seconds instead. A fourth widget showing chat won't connect.

## Watch Sync (optional)

Watch Sync shows the chat of whatever Twitch channel you have open in your browser, and can follow the tab you're watching. Skip this section if you don't want it: everything above works without it.

It has two parts: **Twitchify Watch Sync Helper**, a free app for your PC from this repo, and the **Twitchify Watch Sync** browser extension. The extension reads the addresses of your open Twitch tabs and sends the channel names to the helper, and the widget listens to the helper. On its own, the extension does nothing.

### Install Twitchify Watch Sync Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download the latest **Twitchify Watch Sync Helper** installer (`.msi`) from [Releases](https://github.com/QaemAlManasif/twitchify-watch-sync-helper/releases/latest).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

> **SmartScreen will warn you**
>
> The installer isn't code-signed yet, so Windows may show a blue **Windows protected your PC** box. Choose **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

> **Used Watch Sync with Qaem Hub before?**
>
> The helper uses the same port and the same folder, so your settings are kept and nothing needs re-importing in iCUE.

> **What the helper does**
>
> The helper passes channel names from your browser to the widget. It runs with iCUE, staying asleep until iCUE is open.

### Add the browser extension

**On Chrome**, and any Chromium browser, install [Twitchify Watch Sync](https://chromewebstore.google.com/detail/mnjkbbgbhhabombhiceokpikehdegajp) from the Chrome Web Store. That's the whole step.

**On Firefox**, Watch Sync is coming soon.

### Turn it on in the widget

1. On the EDGE, open **Preferences** (the sliders button in the header).
2. Turn on **Channels open in my browser**.
3. Optionally, turn on **Follow the focused tab** so the chat switches with you.

Your open channels appear under a **Watching** heading in the channel list, with the focused tab marked.

The **Connection** section at the top of Preferences shows **Twitch**, **Helper** and **Extension** as three live indicators, so you can see exactly which piece isn't talking. The extension's toolbar badge shows how many channels are being shared, and its popup shows whether the helper and the widget are connected.

> **Privacy**
>
> Only channel names travel, and only to `127.0.0.1`, your own PC. No page content, no cookies, no messages, and nothing goes to any server. See the [Twitchify privacy policy](https://qaemdev.com/legal/privacy/twitchify).

## Troubleshooting

### The code expired, or nothing happened after I approved it

Codes are valid for a limited time. Tap **Cancel**, then **Connect Twitch** again for a fresh one.

- If the browser never opened, use **Copy link** and paste it somewhere yourself. Some hosts block a widget from opening links.
- The code survives a reload, so if the widget restarted mid-sign-in, it's still waiting.

### It says "sign out and connect again"

A feature needs a permission that your sign-in predates. Twitch can't add permissions to an existing token, so the fix is a fresh sign-in.

- Open **Preferences**, scroll to the bottom, tap **Sign out**, then connect again.
- Nothing is lost. Your layouts, pins and preferences are kept.

### I can't see the moderation buttons

Moderation tools only appear in channels where you actually have moderator powers.

- In a channel you only watch, tapping a message shows a note instead of buttons. That's expected.
- Stream info, clip, marker, ad break and raid are for your own channel only.
- If you were made a moderator recently, sign out and connect again so the list refreshes.

### Chat is empty, or says it can't read this chat

- Check the **Connection** indicators in Preferences. If Twitch isn't green, it's a network or sign-in problem, not the channel.
- A channel with no messages since you opened it looks empty. The widget shows live chat, not history.
- If it mentions authorization, sign out and connect again.

### Watch Sync says "helper offline" or "Qaem Hub offline"

The widget can't reach the helper on `127.0.0.1:57123`.

- Check that **Twitchify Watch Sync Helper** is installed (Settings > Apps > Installed apps). If it isn't, install it as above. Qaem Hub isn't needed any more.
- iCUE needs to be open too: the helper sleeps when it isn't.
- Tap the **Start helper** button beside the indicators in Preferences.
- If a firewall is blocking loopback connections, allow `TwitchWatchHelper.exe`.
- Still stuck? The log is at `%LOCALAPPDATA%\TwitchModeration\helper.log`.

### The helper is running, but the extension shows "not detected"

- Open the extension's popup from the browser toolbar. It reports whether it can see the helper.
- The badge shows a number when channels are being shared. No number means no Twitch tabs are open, or the extension isn't talking to the helper.
- Reload the extension from `chrome://extensions` and open a Twitch tab.

### A custom panel is blank

Most ordinary web pages refuse to be embedded in another page, and the Twitch dashboard is one of them. There's no way around that from outside.

- Use links built for embedding, such as StreamElements or Streamlabs overlays, alert boxes and goal bars.
- These are the same links you'd paste into an OBS browser source.

### The widget looks cramped, or the text is too small

- iCUE's settings for the placed widget include a **Text size** group: an overall slider, plus one each for chat, the channel list, buttons and the dashboard.
- Each copy of the widget has its own, so a Stats tile can run large while chat stays dense.
- In Preferences, **Density** and **Button size** change how much fits on screen.

## Uninstall

Go to Settings > Apps > Installed apps > **Twitchify Watch Sync Helper** > Uninstall. Its settings and log stay in `%LOCALAPPDATA%\TwitchModeration`; delete that folder to remove them as well. Remove the browser extension from your browser, and the widget from iCUE, separately.

---

More help: [the Twitchify setup guide on qaemdev.com](https://qaemdev.com/guides/twitchify-setup) · [Twitchify on qaemdev.com](https://qaemdev.com/products/twitchify) · [all QaemDev guides](https://qaemdev.com/guides)
