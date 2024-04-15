## 📦 Setting Up MagicChatbox with Pulsoid and VRChat

### 💻 Requirements
- MagicChatbox application
- Mobile device (iOS or Android) with Bluetooth 
- Pulsoid account with a 'BRO plan' subscription
- [Supported heart rate monitor](https://www.blog.pulsoid.net/monitors?from=faq)
- VRChat

### 🔧 Installation and Configuration Steps

1. **Download and Install MagicChatbox:** Obtain the MagicChatbox application from its official [GitHub page](https://github.com/BoiHanny/vrcosc-magicchatbox).

2. **Create a Pulsoid Account and Subscribe to the 'BRO plan':** Visit [Pulsoid](https://pulsoid.net/) to sign up and subscribe to the '[BRO plan](https://pulsoid.net/pricing)'.

3. **Enable OSC in VRChat:** Follow the [YouTube guide](https://www.youtube.com/watch?v=OHjN_q6RqGY&t=80s) to enable OSC for integration with VRChat.

4. **Download the Pulsoid Mobile App:** Available for [iOS](https://pulsoid.net/s/ios-app) or [Android](https://play.google.com/store/apps/details?id=com.pulsoid.swung).

5. **Connect Your Supported Heart Rate Device:** Sign into your Pulsoid account on the mobile app and connect your supported device to start transmitting data.

📢 **Note:** A 'BRO plan' subscription and a compatible heart rate monitor with BLE support are required. 📢

### Connecting Pulsoid to MagicChatbox

The updated authentication methods for connecting Pulsoid to MagicChatbox include:

#### Automatic Setup

1. In MagicChatbox, go to `Options > Pulsoid heart rate options` and click on "Connect with Pulsoid". This opens a new browser window.

    ![Connect with Pulsoid](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/6f551dda-6daa-4554-a29c-3f9d3bc33e43)

2. Log into your Pulsoid account with an active BRO subscription and click on "Authorize app".

    ![Authorize App](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/6b596ca9-9ea4-4204-833c-55738ec5f251)

3. Once authorized, close the browser and return to MagicChatbox. It should now display "Connected with Pulsoid".

    ![Connected with Pulsoid](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/faa5f37d-5a2d-47c3-863d-4a1a2378ed74)

4. Ensure your heart rate device is connected to your Pulsoid account.

#### Manual Setup

1. Navigate to `Options > Pulsoid heart rate options` in MagicChatbox, and select "Manual web authorization".

    ![Manual Web Authorization](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/a1f90510-fdbe-4239-afbe-6b0e3afee61b)

2. Click "Start web authentication with Pulsoid".

    ![Start Web Authentication](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/2e1a03d8-7133-48b2-b445-f873eb70afdb)

3. After logging in and authorizing in the new browser window, you'll be redirected to a page showing an authorization token.

    ![Authorization Token](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/46a04ec3-e745-41ba-bd8c-67a7ea91b604)

4. Copy this token, paste it into MagicChatbox, and click "Connect".

    ![Paste Token and Connect](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/ca125596-8c42-4a5d-a4ba-b9a173cea493)

To disconnect Pulsoid from MagicChatbox, click the red "X" button.

![Disconnect Pulsoid](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/783aeca9-330c-4c91-b95a-94014ec2a623)