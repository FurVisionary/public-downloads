Setup guide (English)
Setup takes about 5 minutes and is done once. You need Windows, iCUE 5.44+, the Discord desktop app and a free Discord account.
1.	Install the Connector. Download FunkraumConnector.zip, unzip it anywhere and double-click Install.cmd. No admin rights needed. The Connector now runs invisibly and starts with Windows. A folder opens when it is done.
2.	Create your Discord application. Open discord.com/developers/applications and click New Application. Name it e.g. Funkraum and accept the terms.
3.	Copy two values. Go to OAuth2 on the left. Copy the Client ID. Click Reset Secret and copy the Client Secret.
4.	Add the redirect. On the same OAuth2 page, under Redirects, add http://localhost and click Save Changes.
5.	Connect. In the Connector folder, double-click Discord-Setup.cmd. Paste the Client ID and the Client Secret (the secret stays hidden while you paste).
6.	Authorize. Discord shows an “Authorize” window on your PC. Check the permissions and click Authorize.
7.	Add the widget. In iCUE, add Funkraum to your XENEON EDGE. Wide (XL) and medium (L) slots show the full layout; S and M show the compact layout.
Optional: write into your own server. In Discord, open your server channel’s settings → Integrations → Webhooks → New Webhook → Copy Webhook URL. Then run Webhook-Setup.cmd and paste the URL. A write box appears in Funkraum for that channel.
Optional: squad list. In your server settings → Widget, turn on Enable Server Widget, copy the server ID and paste it into the Funkraum settings in iCUE (Squad server ID).
Remove everything: run Uninstall.cmd in %LOCALAPPDATA%\FunkraumConnector, then delete the application in the Discord Developer Portal.

FAQ & privacy (English)
Why do I need my own Discord application? Discord only lets an application control voice and read chats on the PC of its owner. Creating your own free application is what makes this possible without a bot and without your account token.
Why do I need the Connector? iCUE widgets cannot talk to the Discord app directly. The Connector is a small script-based helper that runs only on your PC and passes commands between Funkraum and Discord.
Do I need SteelSeries Sonar or other audio software? No. Device selection uses the devices Discord itself shows.
Can I send messages? Not as yourself – Discord’s local interface only allows reading. Use “Open in Discord”, or set up webhooks to write into your own server (shown with an APP tag).
Windows or my antivirus warns about the Connector. The scripts are new and unsigned, so SmartScreen may ask once. All files are plain text you can open and read.
Funkraum says “Discord is not open”. Start the Discord desktop app; Funkraum connects within a few seconds. The browser version of Discord does not work.
Camera, screen share, chats or notifications are missing. Open Voice & Devices in Funkraum and tap Reconnect, then click Authorize in Discord again.
Privacy: Everything stays on your PC. Your Client Secret, sign-in and webhooks are stored encrypted for your Windows account (DPAPI). The Connector only talks to the Discord app on your PC and to discord.com (sign-in and webhooks). It accepts commands only from widgets on your PC, never from websites. Funkraum collects no data and sends nothing to the maker.
Support: support e-mail and website – see checklist below.
