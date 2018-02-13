Before starting `run.bat`, there are a few things you will need to configure.

***

### Step 1: Installing Python 3.6.4

You can download Python 3.6.0 [at the bottom of this page](https://www.python.org/downloads/release/python-364/), under 'Files'

##### You MUST select 'Add Python to environment variables' when installing! The script will not be able to find the Python installation otherwise!
###### Note: May also be 'Add Python 3.6 to PATH'
![setup_img_0](https://i.imgur.com/kjtwNWb.png "Installer PATH setting")
![setup_img_1](https://i.imgur.com/h7rkbWd.png "Environment Variables Setting")

***

### Step 2: Obtaining Google Python Api Key

1. [Go Here](https://console.developers.google.com/projectselector/apis/credentials?supportedpurview=project) and follow the prompt in the center of the screen to create a new Project.
2. Once the project is created, you should be redirected to the Credentials page. If not, [click here](https://console.developers.google.com/apis/credentials).
3. Select 'Create credentials' and choose 'API key'

![setup_img_2](https://i.imgur.com/mLjZlWB.png "API Key Menu")

4. Done! The provided API key will be used later.

***

### Step 3: Getting the Google Custom Search Engine ID

1. [Go Here](https://cse.google.com/cse/create/new) to setup a Custom Search Engine.
2. In the 'Sites to search' field, copy and paste `https://minecraft.curseforge.com`

![setup_img_3](https://i.imgur.com/9gQbNyG.png "Sites to search")

3. Click 'Create' at the bottom of the form, and on the next page, copy everything after `congrats?cx=` in the URL.

![setup_img_4](https://i.imgur.com/jDlqCsw.png "CSE ID")

4. This is the CSE ID. Keep this somewhere accessible, as we will now be configuring the script.

***

### Step 4: Configuring `config.txt`

There are five parameters in this file that need to be configured: `api_key`, `cse_id`, `path_old_ver`, `path_new_ver`, and `modpack_name`.

1. Replace `API_KEY` with the API key you obtained in Step 2.
2. Replace `CSE_ID` with the CSE ID string you obtained in Step 3.
3. The parameters `path_old_ver` and `path_new_ver` need the full path to the `mods` folder of your modpacks.

Examples: 
- `path_old_ver = C:\Users\Name\Documents\Curse\Minecraft\Instances\MODPACK_OLD\mods` 
- `path_new_ver = C:\Users\Name\Documents\Curse\Minecraft\Instances\MODPACK_NEW\mods`

4. `modpack_name` will be the header of the generated `changelog.html`. I would recommend setting this with the following format: `modpack name - modpack version`, but you could really set this to anything.

Eg. `modpack_name = FTB Revelation - 1.4.0` or `modpack_name = FTB Revelation 1.3.0 => 1.4.0`

***

### Step 5: Save `config.txt` and start `run.bat`

For now, when the script runs, an oauth2 error will appear in the terminal. I'm working on fixing it, but the script should work regardless.

A file `changelog.html` will be generated, and once the script is finished, will be populated with the mod changelogs.