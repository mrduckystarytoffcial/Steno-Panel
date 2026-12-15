Steno Panel
A custom Minecraft server management panel with themes, custom cursors and a Pterodactyl-style blueprint system. Start, stop and restart your server, watch the live console, send commands, and check the status of any public IP such as a play.gg server.
Features
• Start, stop and restart a Minecraft server on the same machine.
• Live console with a command box.
• Status checker for any public Minecraft IP: online or offline, version, players.
• Custom UI with switchable themes: Dark, Neon, Minecraft Green, Nether and Retro Terminal.
• Custom cursors: Pickaxe, Sword, Diamond and Classic. Choose one in Settings.
• Blueprints: small add-on folders that add new pages, buttons or themes to the panel, in the style of Pterodactyl blueprints.
• Password login.
Important note
Start, stop and console commands work only for a server running on the same machine as the panel, such as your Prized box. A play.gg server gives you only a public IP, so for it the panel shows status and player count only.
Requirements
• Node.js 18 or newer
• Java 17 or newer
• A Minecraft server jar such as Paper, saved as server/server.jar
• A GitHub account and a Prized account (free workspaces start with $30 of credit)
Install on Prized
1.  Create a free workspace at prized.dev.
2.  In your terminal, run the one-command signup, which also starts a box:
npx prized
3.  Open a shell on your box and clone the panel:
git clone https://github.com/mrduckystarytoffcial/Steno-Panel
cd steno-panel
4.  Install the dependencies:
npm install
5.  Create your settings file and edit it:
cp .env.example .env
nano .env
6.  Put your Minecraft jar in the server folder as server.jar, then accept the EULA:
echo "eula=true" > server/eula.txt
7.  Start the panel:
npm start
8.  Open http://localhost:3000 in your browser. Prized forwards the box ports to localhost.
One-line install
After you upload the project to GitHub, this single command installs everything:
git clone https://github.com/mrduckystarytoffcial/Steno-Panel&& cd steno-panel && npm install && cp .env.example .env && npm start
Settings (.env)
• PANEL_PASSWORD: your login password. Change it.
• SESSION_SECRET: any long random text.
• PORT: panel port, default 3000.
• SERVER_DIR: folder with server.jar, default ./server
• JAVA_ARGS: memory flags, for example -Xms1G -Xmx2G
• DEFAULT_THEME: dark, neon, minecraft, nether or retro
• DEFAULT_CURSOR: pickaxe, sword, diamond or classic
Themes and cursors
Open Settings in the panel and pick a theme and a cursor. Your choice is saved in the browser. To add your own theme, create a file in public/themes with your colors, and add its name to the theme list.
Blueprints
A blueprint is a folder inside the blueprints directory. Each one has a blueprint.json file with its name, author and version, plus optional files: a page, a stylesheet and a script. Steno Panel loads every blueprint at startup.
To install a blueprint, copy its folder into blueprints and restart the panel. To remove it, delete the folder and restart.
Project files
• package.json: dependencies and start command
• .env.example: example settings
• server.js: the backend
• public: web page, themes and cursors
• blueprints: add-ons
Security
The panel can run commands on your server. Use a strong password and do not expose it to the internet without HTTPS.
