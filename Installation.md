## Need help?
* **[Join our Support Discord](https://discord.gg/rwybDrg)**
* **[Contact Us](mailto:support@gamersafer.com)**
* **[Submit an Issue/Bug Report](https://github.com/GamerSafer/gs-bans-releases/issues)**

## Dependencies

- Java 16 or newer
- Paper 1.19.2+
- Velocity 3.0.0+
- Bungeecord 1.18.2+
- LuckPerms
- A open port to communicate with our API
- _Optional:_ MySQL / MariaDB for data storage.
- _Optional:_ PlaceholderAPI for placeholders.

> **API Keys**: Once you purchase the [GSBans plugin on MC-Market](https://www.mc-market.org/resources/22802/), you will receive a DM from username “stifflered” with instructions on how to activate your API key. Once you complete those steps, you’ll have everything you need to get started with the plugin.

### 1. Install the GSBans Plugin

![image](https://github.com/GamerSafer/gs-bans-releases/assets/15833072/59b03b11-6bdd-4a3d-ae44-bc695939dcff)  

After receiving your API Key from us, you can download the GSBans plugin from **[the resource page](https://www.mc-market.org/resources/22802/)** on MC-Market, and install it just as you would any other plugin.

Start the server once to generate the required files that will be found in the GSBans folder in your plugins directory.

### 2. Input your API Key

Locate and open the **keyinput.txt** file in the GSBans folder on your server. You will see the two following line:

```properties
api-key=YOUR_API_KEY_HERE
```

Copy and paste the API Key that we provided in the DM sent to you on MC-Market, as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" with the appropriate key. Then save and close the file.

> Note: After you restart the server, this file will be reset as if you hadn't added your key yet. That's normal. The key has been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please [contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw) and we'll be happy to send you a new one.

### 3. Connect your MySQL Database (optional)

Locate and open the **config.yml** file in the GSBans folder on your server. Near the bottom of this file, you will see the following lines:

```yaml
db:
   type: MySQL
   address: localhost:3306
   database: gsbans
   user: username
   password: password
```

For `address:`, change `localhost` to the IP address where your MySQL database is located. You can replace "3306" with the port that you are using for the database.  
Finally, `database` should be replaced with the name of an **existing** database that you previously created where you want to store your GSBans data.

The other two lines, "user:" and "password:" are where you will type your MySQL database username and password so that the plugin can connect.

> Note: If you are using a shared host, you may need to check their website for information on how to add a MySQL database to your server. After you restart the server, the plugin will attempt to generate tables in the database you set.

### 4. Proxy / Multi-Server setup

Install the plugin on each backend server and on the proxy.

Locate and open the **config.yml** file in the GSBans folder on the backend server(s).
Look for the following option and set it to true:

```yaml
single-server: false
```

### 5. Restart Server and Use the GSBans Plugin!

You are now done! With all of these settings in place you can restart the server. Check for any errors in the console to make sure the plugin is properly working.

If you have any other questions, please [contact us](https://minecraft.gamersafer.com/2021/09/02/how-to-install-2fa-on-minecraft-servers-with-gamersafer/#zsvdcvrwgapcpvgfahpdpkfwtrtgvkfknvcw) or join our [Discord community](https://gamersafer.com/discord) for support.