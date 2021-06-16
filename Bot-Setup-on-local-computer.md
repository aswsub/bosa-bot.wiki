# This is the first step to setting up BOSA-bot locally. Do these steps before any other step.

## Downloading requirements to run the bot
-Download source code from 'releases' tab on github or clone using git:
```
git clone https://github.com/absozero/BOSA-bot.git
```
- Requires ***python interpreter downloaded*** and the discord.py module

  - <https://www.python.org/downloads> Install python and remember to select the option to ***install pip in the settings tab*** for the installation since we will be needing that for **installing packages.**

  - After the ***python interpreter has installed, open your terminal***(cmd, bash, powershell, etc.)

  - Enter this in and follow all of the prompts that the terminal may give you(Answer yes to everything it asks so the package installs properly. You can copy from github and past it in the terminal using the clipboard button and using Ctrl/Command-V).

  ```
  python -m pip install -r requirements.txt
  ```
  ![pip](https://cdn.discordapp.com/attachments/829239591952580651/845095266939568158/unknown.png)

  - Congrats! You have finished ***downloading the requirements to run the bot!***
  
## Initial setup to run the bot 
- After the requirements have successfully installed, create an application on the discord developer portal 
  - [Discord developer portal](https://discord.com/developers/applications)
  - After creating a bot in the bot tab, copy the token by pressing the copy button
  - ![Copy](https://cdn.discordapp.com/attachments/829239591952580651/845070279322370092/68747470733a2f2f73636f6e74656e742d6c6178332d312e63646e696e7374616772616d2e636f6d2f762f7435312e323838.png) 

- Then, in the 'bot' folder of the source code ***make a file called info.json.***

  - In ***info.json*** put the following(enter token you copied where it says to put it):
  ```json
  {
    "Token": "YOUR TOKEN GOES HERE"
  }
  ```

  - There is ***one last thing to do*** to be able to run the bot.
  - In bot.py, there should be this code
  ```python
  with open("BOSA-bot/bot/info.json") as f:
    info = json.load(f)
  ```
  - Change the value to this:
  ```python
  with open("info.json") as f:
    info = json.load(f)
  ```
  - Since we will be running the bot from inside the 'bot' folder.

  - ***You are now done with the initial setup!*** 

## Now, head to [Running the bot](Running-bot) to finish up the setup of the bot.