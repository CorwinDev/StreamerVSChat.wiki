# Welcome to the StreamerVSChat wiki!

On this Wiki you can find info about how to setup the plugin, advanced setup tutorials and more!


***
# YouTube Setup
1. First create a project in the [developer console](https://console.developers.google.com/) 

Fill in ProjectName the name of streamervschat or the name you can easily remind

![image](https://user-images.githubusercontent.com/88144943/189118577-2c134854-337e-4c12-830f-94368552198b.png)
Press create

2. The scroll down to explore and enable api's

![image](https://user-images.githubusercontent.com/88144943/189119309-0362e2db-a257-45e5-bc13-7400ee51f9a0.png)

Press it.

![image](https://user-images.githubusercontent.com/88144943/189119908-03940f69-254d-4a1e-9a62-8317ceea37a9.png)

Press it again

3. Search for `youtube data api v3`

![image](https://user-images.githubusercontent.com/88144943/189120208-892979e9-5cf1-4374-aa76-9596dd38d4e1.png)


4. Enable it

![image](https://user-images.githubusercontent.com/88144943/189120420-9581d052-89e7-4ecf-8f1d-6ec391bceeca.png)


5. Press Create Credentials

![image](https://user-images.githubusercontent.com/88144943/189120740-fff4f391-2cc3-4198-b233-904438986392.png)

6. Choose public data

![image](https://user-images.githubusercontent.com/88144943/189120965-2f3a4e4b-21fc-426a-a39d-9a80adc2b71d.png)

7. Press next and copy your apikey

![image](https://user-images.githubusercontent.com/88144943/189121160-f355d96f-15a3-4f4b-897e-bfefc2932809.png)

8. Go to the config and fill-in the apikey

![image](https://user-images.githubusercontent.com/88144943/189121498-95c33292-9199-497c-836a-d655fb17ee34.png)

9. Start livestream and copy the part after the v=

Example: https://www.youtube.com/watch?v=dQw4w9WgXcQ

Fill in dQw4w9WgXcQ

10. Restart server or reload plugin ( /streamervschat reload )
***

# Discord Setup
1. Go to [Discord developer portal](https://discord.com/developers/applications) and login

2. Press the new application button

![image](https://user-images.githubusercontent.com/88144943/189152278-582072dd-aad4-45b8-a791-5b1e78a4344f.png)


3. Fill in the name of your bot (Example: streamervschat) 

![image](https://user-images.githubusercontent.com/88144943/189152566-0d37513a-0ed5-4790-9ae2-3cb3b9be0dc0.png)


4. Press create and then navigate to the bot tab

5. Press add bot and press Yes do it!

![image](https://user-images.githubusercontent.com/88144943/189153910-cd9dcc05-fc69-48c5-be65-8075b0ef2079.png)

6. Enable the message intent.

![image](https://user-images.githubusercontent.com/88144943/189154219-5ce982f2-49fc-4d6d-bb8e-1238f949d22a.png)


7. Invite the bot to your server and fill in the bot token in the config

***

# Twitch Setup

1. Get chat token

Navigate to [Twitchapps](https://twitchapps.com/tmi/) 

2. Press next and login with your twitch account

![image](https://user-images.githubusercontent.com/88144943/189156302-9c5de11b-7b6d-4413-a504-7e95af2f49e9.png)

3. Copy the token and paste it in the config 

![image](https://user-images.githubusercontent.com/88144943/189156768-9d5d1ba0-1d0a-46e4-a1e5-a5c64e910aef.png)

***

# Custom commands setup

We have ability to use custom commands so you can define whatever will be executed.

You need to add it to the config in the following format
```yaml
commands:
 - 'NameOfCommand':
  command: 'CommandtoBeExecuted'
 - 'Placeholder%player%WillBeReplacedWithPlayerName'
  command: 'give %player% diamond 1'
```