# Funkraum – Setup Guide

**English** · [Deutsch](#deutsch)

Funkraum is an iCUE widget for the CORSAIR XENEON EDGE. It shows your Discord voice calls, text channels and DMs on the touchscreen. Setup takes about **5 minutes** and is done once.

**You need:** Windows · iCUE 5.44 or newer · the Discord desktop app · a free Discord account. No SteelSeries or other audio software.

## 1. Install the Connector

1. Download **[FunkraumConnector-1.0.zip](https://github.com/Nextvisionary/public-downloads/raw/main/FunkraumConnector-1.0.zip)** and unzip it anywhere.
2. Double-click **Install.cmd**. No admin rights needed.
3. The Connector now runs invisibly and starts with Windows. A folder opens when it is done.

> Windows SmartScreen may ask once because the scripts are new and unsigned. All files are plain text you can open and read.

## 2. Create your own Discord application

1. Open **[discord.com/developers/applications](https://discord.com/developers/applications)** and click **New Application**.
2. Name it e.g. *Funkraum* and accept the terms.
3. Go to **OAuth2** on the left:
   - **first** add `http://localhost` under **Redirects** and click **Save Changes**,
   - copy the **Client ID**,
   - click **Reset Secret** and copy the **Client Secret**.

> Why? Discord only lets an application control voice and read chats for its owner. Your own application makes this possible without a bot and without your account token.

## 3. Connect

1. In the Connector folder (`%LOCALAPPDATA%\FunkraumConnector`), double-click **Discord-Setup.cmd**.
2. Paste the Client ID and the Client Secret (the secret stays hidden while you paste).
3. Discord shows an **Authorize** window on your PC. Check the permissions and click **Authorize**.

## 4. Add the widget

Add **Funkraum** to your XENEON EDGE in iCUE. Extra large and large slots show the full layout, medium and small slots the compact one. Language, layout, colours and background are in the widget settings in iCUE.

## Optional

- **Write into your own server:** in Discord open your channel's settings → **Integrations** → **Webhooks** → **New Webhook** → **Copy Webhook URL**. Run **Webhook-Setup.cmd** and paste the URL. A write box appears in Funkraum for that channel (messages show an APP tag).
- **Squad list:** in your server settings → **Widget**, turn on *Enable Server Widget*, copy the server ID and paste it into *Squad server ID* in the Funkraum settings.

## Troubleshooting

| Funkraum shows | What to do |
| --- | --- |
| Funkraum Connector not reachable | Run **Install.cmd** again, or restart Windows. |
| Discord is not open | Start the Discord **desktop** app. The browser version does not work. |
| Connect to Discord | Tap **Connect** and click **Authorize** in Discord. |
| Camera, screen share, chats or notifications missing | Open *Voice & Devices* in Funkraum → **Reconnect** → **Authorize** in Discord. |

**My DMs are missing.** Discord does not share your existing DM list. A DM appears in Funkraum as soon as a new message arrives in it, and then stays there with its history. Discord only reports messages it would also show as a Windows notification, so keep notifications on.

Log file: `%LOCALAPPDATA%\FunkraumConnector\connector.log`

## Privacy

Everything stays on your PC. Your Client Secret, sign-in and webhooks are stored encrypted for your Windows account (DPAPI). The Connector only talks to the Discord app on your PC and to discord.com (sign-in and webhooks). It accepts commands only from widgets on your PC, never from websites. Funkraum collects no data.

## Uninstall

Run **Uninstall.cmd** in `%LOCALAPPDATA%\FunkraumConnector`, then delete your application in the Discord Developer Portal.

---

<a id="deutsch"></a>
# Funkraum – Einrichtung

Funkraum ist ein iCUE-Widget für den CORSAIR XENEON EDGE. Es zeigt deine Discord-Sprachkanäle, Textkanäle und DMs auf dem Touchscreen. Die Einrichtung dauert etwa **5 Minuten** und ist einmalig.

**Du brauchst:** Windows · iCUE 5.44 oder neuer · die Discord-Desktop-App · ein kostenloses Discord-Konto. Keine SteelSeries- oder andere Audio-Software.

## 1. Connector installieren

1. **[FunkraumConnector-1.0.zip](https://github.com/Nextvisionary/public-downloads/raw/main/FunkraumConnector-1.0.zip)** herunterladen und irgendwo entpacken.
2. **Install.cmd** doppelklicken. Keine Admin-Rechte nötig.
3. Der Connector läuft jetzt unsichtbar und startet mit Windows. Am Ende öffnet sich ein Ordner.

> Windows SmartScreen fragt eventuell einmal nach, weil die Skripte neu und unsigniert sind. Alle Dateien sind reiner Text, du kannst sie öffnen und lesen.

## 2. Eigene Discord-App anlegen

1. **[discord.com/developers/applications](https://discord.com/developers/applications)** öffnen und auf **New Application** klicken.
2. Namen vergeben, z. B. *Funkraum*, und die Bedingungen bestätigen.
3. Links auf **OAuth2** gehen:
   - **zuerst** unter **Redirects** `http://localhost` eintragen und **Save Changes** klicken,
   - **Client ID** kopieren,
   - auf **Reset Secret** klicken und das **Client Secret** kopieren.

## 3. Verbinden

1. Im Connector-Ordner (`%LOCALAPPDATA%\FunkraumConnector`) **Discord-Setup.cmd** doppelklicken.
2. Client ID und Client Secret einfügen (das Secret bleibt beim Einfügen unsichtbar).
3. Discord zeigt auf deinem PC ein Fenster **Autorisieren**. Berechtigungen prüfen und **Autorisieren** klicken.

## 4. Widget hinzufügen

In iCUE **Funkraum** auf den XENEON EDGE ziehen. Extra large und Large zeigen das volle Layout, Medium und Small das kompakte. Sprache, Layout, Farben und Hintergrund findest du in den Widget-Einstellungen in iCUE.

## Optional

- **In den eigenen Server schreiben:** In Discord die Kanal-Einstellungen öffnen → **Integrationen** → **Webhooks** → **Neuer Webhook** → **Webhook-URL kopieren**. **Webhook-Setup.cmd** starten und die URL einfügen. In Funkraum erscheint ein Schreibfeld (Nachrichten tragen eine APP-Kennzeichnung).
- **Squad-Liste:** Servereinstellungen → **Widget** → „Server-Widget aktivieren“, Server-ID kopieren und in den Funkraum-Einstellungen unter *Squad Server-ID* eintragen.

## Hilfe bei Problemen

| Funkraum zeigt | Was tun |
| --- | --- |
| Funkraum Connector nicht erreichbar | **Install.cmd** erneut starten oder Windows neu starten. |
| Discord ist nicht geöffnet | Die Discord-**Desktop**-App starten. Die Browser-Version funktioniert nicht. |
| Mit Discord verbinden | **Verbinden** antippen und in Discord **Autorisieren** klicken. |
| Kamera, Bildschirm, Chats oder Benachrichtigungen fehlen | In Funkraum *Sprache & Geräte* → **Neu verbinden** → in Discord **Autorisieren**. |

**Meine DMs fehlen.** Discord gibt die Liste deiner bestehenden DMs nicht heraus. Eine DM erscheint in Funkraum, sobald darin eine neue Nachricht ankommt, und bleibt danach samt Verlauf erhalten. Discord meldet nur Nachrichten, für die es auch eine Windows-Benachrichtigung zeigen würde, lass Benachrichtigungen also an.

Protokoll: `%LOCALAPPDATA%\FunkraumConnector\connector.log`

## Datenschutz

Alles bleibt auf deinem PC. Client Secret, Anmeldung und Webhooks liegen verschlüsselt für dein Windows-Konto (DPAPI). Der Connector spricht nur mit der Discord-App auf deinem PC und mit discord.com (Anmeldung und Webhooks). Befehle nimmt er nur von Widgets auf deinem PC an, nie von Webseiten. Funkraum sammelt keine Daten.

## Deinstallieren

**Uninstall.cmd** in `%LOCALAPPDATA%\FunkraumConnector` starten und danach die App im Discord Developer Portal löschen.

---

Discord and related names are trademarks of Discord Inc. Funkraum is not affiliated with or endorsed by Discord.
