# Setup  
You'll need a few things before starting.  
The [Example](https://github.com/MizaGBF/MizaBOT/tree/master/example) folders contain `config.json` and `settings.yaml`, retrieve and put those beside the `bot.py` file.
Disclaimer, the procedure might evolve in the future, I'm sorry if those instructions are inaccurate.  
Also, you'll need to be familiar with [git](https://git-scm.com/) and [Python](https://www.python.org/).  

### Setting up the Discord Application
First, we'll generate the bot Discord credentials.  
1. Go to [https://discord.com/developers/applications](https://discord.com/developers/applications)
2. Click on **New Application** and input a name
3. On your application page, click on the **Bot** tab on the left, then **Add Bot** and **Yes, do it** (rename your bot if you get an error)
4. You can now **click to reveal the token**, copy it to the bot `config.json` file, in the `tokens` → `discord` field
5. Enable the *PRESENCE INTENT* and *SERVER MEMBERS INTENT* on the bot pag 
6. (Optional) You can change the Bot Avatar on the botpage
  
### Setting up Google Drive  
[Google Drive](https://www.google.com/drive/) is used to load and save data, as Heroku offers no persistent storage.  
In the same way as discord, you'll need credentials, and it's a bit more complicated.
1. On your Google account, go to [https://console.developers.google.com/apis/credentials](https://console.developers.google.com/apis/credentials)
2. Click on **Create Credentials** at the top, and then **Create OAuth client ID**
3. Select **Web Application** and input a name
4. In **Authorised Javascript origins**, add `http://localhost:8080`
5. In **Authorised redirect urls**, add `http://localhost:8080/` (don't miss the extra `/`)
6. Click **Create**
7. On the application page, you can click **Download JSON** to retrieve your credentials
8. Also, copy and paste the **Client ID** and **Client secret** on the right, to a safe place, we'll need those later.
9. You'll need [Python](https://www.python.org/downloads/) on your computer.
10. Make a new file, in a different place than the bot files, named `whatever.py`
11. Open `whatever.py` and paste:  
```python
from pydrive.auth import GoogleAuth

gauth = GoogleAuth()
gauth.LocalWebserverAuth()
gauth.SaveCredentialsFile("credentials.json")
```  
  
12. Install [PyDrive](https://pypi.org/project/PyDrive/) with the command `pip install PyDrive` or `python -m pip install PyDrive` from a Windows commad prompt  
13. Place `settings.yaml` beside `whatever.py` and open it
14. Inside, input the **Client ID** and **Client secret** you copied earlier and save
15. Run `whatever.py`, it should open your Web Browser and let you authentificate yourself
16. **If everything went well**, a new file named `credentials.json` should have appeared. **Move this file to the bot folder**, beside `bot.py`. Do the same for `settings.yaml`.    
17. Now go to [Google Drive](https://www.google.com/drive/) in your Web Browser and create two folder (one for the save data, one for the various files the bot might need). You can also create a third for the Bot Uploads but it's unused at the time of this writing.  
18. Open `config.json` and add the folder IDs in `tokens` (`drive` is the save folder ID, `files` is the file folder ID, `upload` is the upload folder ID). Put them between `"` quotes or you'll get an error.
You can retrieve a folder ID from its URL in your browser (example: `https://drive.google.com/drive/folders/Bunch_of_characters`, the ID is `Bunch_of_characters`)

### Setting up Twitter (Optional)  
Some commands interacting with [Twitter](https://twitter.com) are enhanced via the Twitter API.  
This step is optional and follow the same steps as my [Raidfinder](https://github.com/MizaGBF/Raidfinder) application.  
1. Go to [https://developer.twitter.com/en/apply/account](https://developer.twitter.com/en/apply/account) to apply for a Developper account. You'll need a phone number linked to your account like in the past, but they also request a bit more informations to be sure you won't be misusing the API. You don't need to give personal informations.
2. Once you have been approved, go to https://developer.twitter.com/en/apps to create a new App. For the website URL, just put whatever you want (i.e. google.com), it doesn't matter. Just ignore what isn't required.  
3. In your app details, "Keys and tokens" tab, you'll find your consumer keys and access tokens (you may have to click create for these ones).
4. Open `config.json` and put your keys in the `twitter` section, between `"` quotes.  

At this point in time, your bot folder should look that way, or similar:  
![Folder](https://cdn.discordapp.com/attachments/614716155646705676/729729904228433981/unknown.png)

### Complete config.json  
You might now want to complete `config.json`.  
1. In Discord, open settings, click on **Appearance** and enable the **Developper Mode**. It allows to right click on anything and copy their IDs.  
2. You want a server for the bot, so please make one. Then right click on the server and copy its ID to `config.json` under `ids` → `debug_server`. Do the same for the channel where you want the bot to put important messages.  
3. Right click on yourself to get your ID and put it under `ids` → `owner`.  
4. Fill the rest of the IDs if you want to but I recommend putting 0 instead as you won't need them for a test run.  
5. You gotta do the same for the bot custom emotes, under `emotes`. Upload an emote of your choice to your bot discord, type an antislash `\` followed by your emote to retrieve the id (example, if it gives you `<:fire:614733962736042005>`, the emote ID is `614733962736042005`). Then, copy the ID to the corresponding emote in `config.json`.  

### Inviting your bot to your server  
1. Go back to the [Bot Page](https://discord.com/developers/applications/)
2. Copy the **Client ID**
3. Insert it into `https://discordapp.com/oauth2/authorize?client_id=HERE&scope=bot&permissions=1074252864` where I put `HERE`
4. Visit the url in your browser and select the server where to invite the bot  
You also can edit the permissions part, in the url, using [this tool](https://discordapi.com/permissions.html).  

### Setting up Heroku
Before starting, you'll need the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) and [git](https://git-scm.com/downloads).  
Keep in mind a free account can only run the bot for around 22 days per month.
1. On your [Dashboard](https://dashboard.heroku.com/apps), click on **New** and **Create new Pipeline**
2. Input a name and click **Create Pipeline**
3. Under Production, click on **Add App** → **Create New App**
4. Input a name and select your region, and click **Create App**
5. Click on your app (the url should be `https://dashboard.heroku.com/apps/your-app-name`)
6. Go to **Deploy** and under **Deploy using Heroku Git** to push the bot to Heroku
7. The bot should be up and running. If not, check under **Worker** if there is a worker sets to `python3 bot.py`. You can also click on **More** and **view logs** to check error messages

### Setting up Pastebin (Very Optional)  
You might have noticed a `pastebin` section in `config.json`.  
It's used for a very specific thing which is voluntary obfuscated in the bot code.  
Long story short, you won't ever need to fill those but I'm still putting the steps here, in case the need arise in the future.  
1. Go to [https://pastebin.com/api](https://pastebin.com/api) (you must be logged in)
2. Get your key under **Your Unique Developer API Key** and input it in `config.json` under `pastebin` → `dev_key`
3. Under `pastebin` → `user`, put your user name
4. Under `pastebin` → `pass`, put your password
5. Save and restart the bot, and use the hidden command `$getPastebinUserKey` to retrieve your user key and put it under `pastebin` → `user_key`. Save and restart again.