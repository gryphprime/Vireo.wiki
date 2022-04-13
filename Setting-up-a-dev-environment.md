## Requirements
* Docker
* Python

## Instructions
1. Create a bot token by following the instructions [here](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).
2. Enable presence intent, server members intent, and message content intent in the `bot` tab.
3. Initialize a MariaDB container using Docker. For example, you can use the following command: 

```
docker run -d --name mariadb -p 127.0.0.1:3306:3306 -v ~/UserData/mariadb:/var/lib/mysql --user 1000:1000 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_PASSWORD=password -e MYSQL_USER=mariadb_user -e MYSQL_DATABASE=mariadb_db mariadb:10.7
```

4. Create a launch configuration file (e.g: `launch.json`). For example, below is the launch configuration for VSCode:

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "main.py",
            "console": "integratedTerminal",
            "justMyCode": true,
            "env": {
                "BOT_TOKEN": "", // Put your bot token here
                "MARIADB_USER": "root",
                "MARIADB_PASSWORD": "root"
                // Optional: MARIADB_URI, MARIADB_PORT, MARIADB_DB
              }
        }
    ]
}
```
5. Invite the bot to your server by using the following link and replacing `YOURCLIENTID` by your bot's client ID (found in the OAuth2/General tab on your developer portal):
`https://discord.com/oauth2/authorize?client_id=YOURCLIENTID&scope=bot%20applications.commands&permissions=535260691521`
