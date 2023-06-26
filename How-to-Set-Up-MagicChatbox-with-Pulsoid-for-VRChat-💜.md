## 📦 Setting Up MagicChatbox with Pulsoid and VRChat

![MagicChatbox Image](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/ebe460c4-2a00-45fe-bba2-bbf54795ade6)

💻 **Requirements:**
* MagicChatbox application
* Mobile device iOS or Android with Bluetooth 
* Pulsoid account with a 'BRO plan' subscription
* [Supported heart rate monitor](https://www.blog.pulsoid.net/monitors?from=faq)
* VRChat

🔧 **Installation and Configuration Steps:**
1. **Download and Install MagicChatbox:** Obtain the MagicChatbox application from its official [GitHub page](https://github.com/BoiHanny/vrcosc-magicchatbox).

2. **Create a Pulsoid account and Subscribe to the 'BRO plan':** Visit [Pulsoid](https://pulsoid.net/) and sign up for an account. Subscribe to the '[BRO plan](https://pulsoid.net/pricing)', which provides access to advanced widgets and tools, including the heart rate display feature in MagicChatbox.

3. **Generate an API Key on Pulsoid:** Log into your Pulsoid account and [create a new API key](https://pulsoid.net/ui/keys).

4. **Connect Pulsoid to MagicChatbox:** Open MagicChatbox, navigate to `Options > Heart monitoring options`, and enter the created access token into the `Pulsoid access token box`.

5. **Enable OSC in VRChat:** OSC is a crucial feature to make the MagicChatbox application work effectively with VRChat. Please follow the instructions in this [YouTube video](https://www.youtube.com/watch?v=OHjN_q6RqGY&t=80s) to enable OSC.

6. **Download the Pulsoid mobile app:** Get the latest version of the free Pulsoid mobile app for [iOS](https://pulsoid.net/s/ios-app) or [Android](https://play.google.com/store/apps/details?id=com.pulsoid.swung).

7. **Connect your Pulsoid Supported device:** Sign in with your recently created account, and connect your Pulsoid Supported device. Once connected, click on the device and it will automatically start sending real-life data to the Pulsoid servers. This way, MagicChatbox can use the Pulsoid API to show it in real time in the chatbox.


📢**Note: Pulsoid requires a 'BRO plan' subscription** to create an API key and to display your heart rate in real-time using Pulsoid-supported devices in MagicChatbox.Make sure to use a **supported heart rate monitor with BLE support**, such as Polar H10 or CooSpo, to use as a heartbeat data source for the Pulsoid app.📢

For more information, visit the [Pulsoid FAQ](https://pulsoid.net/faq).
