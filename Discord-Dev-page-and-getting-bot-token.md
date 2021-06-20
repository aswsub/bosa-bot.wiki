# This is also an important part of the setup process and CANNOT be skipped
## Discord Developer portal and getting Bot token 
- After the requirements have successfully installed, create an application on the discord developer portal 
  - [Discord developer portal](https://discord.com/developers/applications)
  - After creating a bot in the bot tab, copy the token by pressing the copy button
  - ![Copy](https://cdn.discordapp.com/attachments/829239591952580651/845070279322370092/68747470733a2f2f73636f6e74656e742d6c6178332d312e63646e696e7374616772616d2e636f6d2f762f7435312e323838.png) 

- Then, in the folder of the source code where bot.py is ***make a file called info.json.***

  - In ***info.json*** put the following(enter token you copied where it says to put it, basically replace where it says to put your token underneath. Replace everything between the quotation marks with the token, but don't delete the quotation marks themselves):
  ```json
  {
    "token": "YOUR_TOKEN_HERE"
  }
  ```
  - Since we are making a variable with the token in it that the bot.py file can call, it uses the token inside the variable to run the discord bot.
  - **We have finished the setup of the bot. Now all there is is to run the bot.**

## Now, head to [Running the bot](Running-bot) to start running and using the bot on the discord service.