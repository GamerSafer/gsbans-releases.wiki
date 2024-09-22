# Installation - Standalone Server

> 🔑 **API Keys:** Within 24 hours after you sign up for the [GSBans for Minecraft service](https://minecraft.gamersafer.com/pricing/), you will receive an email with your new API Key, which you'll need to activate the plugin. If you have not received your Key within 24 hours, please [contact us](https://gamersafer.com/contact).

**1. Install GSBans**

<img width="868" alt="Screenshot 2024-09-21 at 10 30 47 PM" src="https://github.com/user-attachments/assets/ac564b08-935b-4902-acb2-a8758c88ee9c">

After receiving your API Key from us within 24 hours of signup, you can download the GSBans plugin from our **[Releases page](https://github.com/GamerSafer/gsbans-releases/releases)** and install it like any other Spigot or Paper plugin. Start the server once to generate the required files that will be found in the GSBans folder in your plugins directory.

> ℹ️ **Note:** You may see several errors or notices in your server's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the server again and move to the next steps.

**2. Input your API Key**

![](https://github.com/user-attachments/assets/c73683ff-d242-4d6a-8306-37e394877736)


*An example of the keyinput.txt file where you'll paste your API Key*

Locate and open the **keyinput.txt** file in the GSBans folder on your server. You will see the following line:

- **api-key=YOUR_API_KEY_HERE**

Copy and paste the API Key you received in the email that we sent to you after you signed up for the service, as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" with the appropriate key. Then save and close the file.

> ℹ️ **Note:** After you restart the server, this file will be reset as if you hadn't added your key yet. That's normal. The key has been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://gamersafer.com/contact)** and we'll be happy to send you a new one.

**3. Restart Server**

You're now done! With all of these settings in place, restart the server.

---

# Installation - Proxy Network

> 📢 **IMPORTANT:** Installing GSBans on a Velocity, Bungee, or Waterfall proxy network is very similar to installing on a single server, with a few exceptions. By following the tutorial on this page, when a player is banned on one server, the ban is enforced across all servers in the network.

[Installation - Single Server](https://github.com/GamerSafer/gsbans-releases/wiki/Installation#installation---single-standalone-server)

**1. Install GSBans ON THE PROXY**

<img width="868" alt="Screenshot 2024-09-21 at 10 30 47 PM" src="https://github.com/user-attachments/assets/ac564b08-935b-4902-acb2-a8758c88ee9c">


After receiving your API Key from us within 24 hours of signup, you can download the GSBans plugin from our **[Releases page](https://github.com/GamerSafer/gsbans-releases/releases)** and install it like any other Velocity or Waterfall plugin. Start the proxy once to generate the required files in the GSBans folder in your plugins directory.

> ℹ️ **Note:** You may see several errors or notices in your proxy's console when you first install the plugin, but this tutorial will clear those up. With the files now generated in your plugins directory, you can stop the proxy again and move to the next steps.

**2. Install GSBans Plugin ON THE SERVERS**

![Untitled](https://user-images.githubusercontent.com/73274299/194616675-654e9685-6ce3-4c75-a762-b97f31a802e4.png)

With GSBans set up on the network, you will also need to install the plugin on each server and change one line in **config.yml** so that the plugin knows to communicate with the connected Velocity, Bungee, or Waterfall proxy. Near the bottom of the file, look for "**single-server:**" and set this to "false". Then save the file and restart each server where the plugin is installed.

**3. Back on the Proxy - Input your API Key**

![](https://github.com/user-attachments/assets/c73683ff-d242-4d6a-8306-37e394877736)

*An example of the keyinput.txt file where you'll paste your API Key*

Locate and open the **keyinput.txt** file in the GSBans folder on your proxy. You will see the following line:

- **api-key=YOUR_API_KEY_HERE**

Copy and paste the API Key you received in the email that we sent to you after you signed up for the service, as shown in the screenshot above. Replace "YOUR_API_KEY_HERE" with the appropriate key. Then save and close the file.

> ℹ️ **Note:** After you restart the proxy, this file will be reset as if you hadn't added your key yet. That's normal. The key has been encoded and stored elsewhere as an extra layer of protection. If you are ever in need of resetting your API Key, please **[contact us](https://gamersafer.com/contact)** and we'll be happy to send you a new one.

**4. Restart Network**

You are now done! With all of these settings in place, you can restart the proxy.

---