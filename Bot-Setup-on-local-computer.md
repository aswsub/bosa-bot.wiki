# This is the first step to setting up BOSA-bot locally. Do these steps before any other step.

## Downloading requirements to run the bot
-Download source code from 'releases' tab on github or clone using git:
```
git clone https://github.com/absozero/BOSA-bot.git
```
- Requires ***python interpreter downloaded*** and the discord.py module with its subdependencies

  - <https://www.python.org/downloads> Install python and remember to select the option to ***install pip in the settings tab*** for the installation since we will be needing that for **installing packages.**

  - After the ***python interpreter has installed, open your terminal***(cmd, bash, powershell, etc.)
  - Change the terminal directory to the location of requirements.txt. You can do this by entering this in the terminal:
```shell
cd "full path to the folder where requirements.txt is stored" 
```
- An example of changing the directory:
```shell
(ex: cd C:/Users/Name/Desktop/bot, where inside the folder "bot" the "requirements.txt" file is located)
```
  - Enter this in and follow all of the prompts that the terminal may give you(Answer yes to everything it asks so the package installs properly. You can copy from github and past it in the terminal using the clipboard button and using Ctrl/Command-V).

  ```
  pip install -r requirements.txt
  ```

  - Congrats! You have finished ***downloading the requirements to run the bot!***
  
## Initial setup to run the bot 
- After the requirements have successfully installed, create an application on the discord developer portal 
  - [Discord developer portal](https://discord.com/developers/applications)
  - After creating a bot in the bot tab, copy the token by pressing the copy button
  - ![Copy](https://cdn.discordapp.com/attachments/829239591952580651/845070279322370092/68747470733a2f2f73636f6e74656e742d6c6178332d312e63646e696e7374616772616d2e636f6d2f762f7435312e323838.png) 

- Then, in the 'bot' folder of the source code ***make a file called info.py.***

  - In ***info.py*** put the following(enter token you copied where it says to put it):
  ```python
  token = 'YOUR TOKEN'
  ```
  - Since we are making a variable with the token in it that the bot.py file can call, it uses the token inside the variable to run the discord bot.
  - ***You are now done with the initial setup!*** 

## Now, head to [Running the bot](Running-bot) to finish up the setup of the bot.