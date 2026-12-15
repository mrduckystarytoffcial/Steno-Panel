Steno Panel
A themeable web panel for your Minecraft server. Start, stop and restart the server, watch the live console, send commands, and check any public server IP, such as one hosted on play.gg.
Switch between themes and custom cursors, and add new pages or themes by dropping a blueprint folder into the project.
Quick start
Run this on your Prized box:
```bash
git clone https://github.com/mrduckystarytoffcial/Steno-Panel.git && cd Steno-Panel && bash install.sh && npm start
```
Then open http://localhost:3000 and log in with the password the installer printed.
Before you press Start in the panel, add your Minecraft jar. See Add your Minecraft server.
What you get
Start, stop, restart and force-kill a Minecraft server
Live console with command history (up and down arrow keys)
Server status checker for any public Minecraft address
5 themes: Blueprint, Nether, Meadow, Amber terminal, The End
4 custom cursors: Classic, Pickaxe, Sword, Diamond
Blueprints: add-on folders with their own pages, styles, scripts and themes
Password login that locks out repeated wrong guesses
What works with play.gg
Start, stop and console commands work only for a Minecraft server that runs on the same machine as the panel, such as your Prized box.
A server hosted on play.gg gives you only a public IP. For that one, the panel's Server status page shows whether it is online, its version and its player count.
Requirements
Node.js 18 or newer
Java, if the Minecraft server runs on the same machine (Java 21 for current Minecraft versions)
A Minecraft server jar, for example Paper: https://papermc.io/downloads/paper
Put the project on GitHub
GitHub does not unpack a `.zip` you upload.
Unzip `steno-panel.zip` on your computer.
Open https://github.com/mrduckystarytoffcial/Steno-Panel
Click Add file, then Upload files, and drag in the contents of the unzipped folder.
Include the hidden files `.gitignore` and `.env.example`. If you cannot see them, turn on "show hidden files" in your file manager.
Click Commit changes.
Install on Prized
Make an account at https://prized.dev and run this in your terminal. It signs you up and starts a box on your free credit:
```bash
   npx prized
   ```
If you get stuck, follow the quickstart: https://prized.dev/docs/quickstart
Open a terminal inside your Prized box.
Install Java if the box does not have it (Debian or Ubuntu):
```bash
   sudo apt-get update && sudo apt-get install -y openjdk-21-jre-headless
   ```
Clone and install the panel:
```bash
   git clone https://github.com/mrduckystarytoffcial/Steno-Panel.git
   cd Steno-Panel
   bash install.sh
   ```
The installer runs `npm install` and creates a `.env` file with a random password. It prints the password once. You can change it any time in `.env`.
Start the panel:
```bash
   npm start
   ```
Open http://localhost:3000. Prized forwards the ports of your box to localhost.
To keep the panel running after you close the terminal, use pm2:
```bash
npx pm2 start server.js --name steno-panel
```
Add your Minecraft server
Download a server jar, such as Paper, and save it as `server/server.jar`.
Accept the Minecraft EULA by creating `server/eula.txt`:
```bash
   echo "eula=true" > server/eula.txt
   ```
Running that command means you accept the Minecraft EULA: https://aka.ms/MinecraftEULA
In the panel, press Start. The console shows the server booting.
Settings
Edit `.env`, then restart the panel.
Name	What it does
`PANEL_PASSWORD`	The login password.
`SESSION_SECRET`	Any long random text.
`PORT`	Panel port. Default 3000.
`SERVER_DIR`	Folder that holds `server.jar`. Default `./server`.
`JAVA_ARGS`	Memory flags, for example `-Xms1G -Xmx2G`.
`DEFAULT_THEME`	`blueprint`, `nether`, `meadow`, `amber`, `end`, or a theme from a blueprint.
`DEFAULT_CURSOR`	`classic`, `pickaxe`, `sword` or `diamond`.
Themes and cursors
Open Appearance in the panel and click a theme or a cursor. Your choice is saved in your browser.
A theme is a set of colour variables. To make your own, add a block like this to `public/style.css`, then add its id and name to `BUILTIN_THEMES` at the top of `public/app.js`:
```css
[data-theme="mytheme"] {
  --bg: #101010; --panel: #1a1a1a; --ink: #f0f0f0; --muted: #999;
  --line: #555; --accent: #ffcc00; --accent-ink: #111;
  --good: #7ee2a8; --bad: #ff8a7a; --warn: #ffd166;
  --console: #080808; --console-ink: #f0f0f0; --grid: rgba(255,255,255,.05);
}
```
Cursors are 32 by 32 SVG files in `public/cursors`. To add one, drop in a file, add a rule for it in `public/style.css`, and add it to the `CURSORS` list in `public/app.js`.
Blueprints
A blueprint is a folder inside `blueprints`. Two examples are included:
`quick-commands`: a page with one-click command buttons
`theme-sunset`: adds the Sunset theme
Each blueprint needs a `blueprint.json`:
```json
{
  "name": "Quick commands",
  "version": "1.0.0",
  "author": "You",
  "description": "What it does.",
  "nav": "Quick commands",
  "page": "page.html",
  "style": "style.css",
  "script": "script.js",
  "themes": [{ "id": "sunset", "name": "Sunset" }]
}
```
Only `name` is required. File names must be plain names with no folders in them.
Field	What it does
`nav` and `page`	Add a menu item that shows the HTML in `page.html`.
`style`	A CSS file loaded with the panel.
`script`	A JavaScript file loaded after the page.
`themes`	Themes defined in your CSS file, listed on the Appearance page.
To install a blueprint, copy its folder into `blueprints` and restart the panel. To remove it, delete the folder and restart.
What a blueprint script can use
Scripts get a global `Steno` object:
Call	What it does
`Steno.command("list")`	Sends a command to the server. Returns a promise.
`Steno.onLog(fn)`	Calls `fn(line)` for every console line.
`Steno.onState(fn)`	Calls `fn({ state, startedAt })` when the server changes state. State is `running`, `stopping` or `stopped`.
`Steno.api(url, body)`	Calls a panel API route. Sends a POST if you give a body.
`Steno.toast("Saved")`	Shows a short message.
Blueprint scripts run inside the panel and can control your server, so only install blueprints you trust.
Project files
`server.js`: the backend
`install.sh`: one-step installer
`public/`: the web page (`index.html`, `style.css`, `app.js`) and `cursors/`
`blueprints/`: add-ons
`server/`: put `server.jar` here
`.env.example`: example settings
Security
The panel can run commands on your server. Use a strong password, and do not expose the panel to the internet without HTTPS.
Troubleshooting
Problem	Fix
"server.jar not found" in the console	Save your jar as `server/server.jar`.
"Could not start Java"	Install Java, then press Start again.
Server stops right after starting	Check the console. Usually the EULA is not accepted. Create `server/eula.txt` with `eula=true`.
The page does not load	Make sure `npm start` is running and the port matches `PORT` in `.env`.
Forgot the password	Open `.env` and read or change `PANEL_PASSWORD`, then restart the panel.
