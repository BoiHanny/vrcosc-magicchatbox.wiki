# **Heart Rate** — Pulsoid & OSC Integration
## Display your heart rate live in VRChat, and let your avatar react to it in real time.

The **Pulsoid Heart Rate** feature in MagicChatbox shows your heart rate in real time, fully integrated with Pulsoid. It works with a range of smartwatches and fitness trackers such as **Apple Watch**, **Garmin** and **Fitbit**, in both VR and desktop mode.

<img alt="Heart rate displayed in MagicChatbox" src="https://github.com/user-attachments/assets/65036cc5-586f-4b03-905b-2a6563af18a4" />

<br>

---

## `What do I need?`

- Before you start, make sure you have the following:

  1. The **MagicChatbox** application.
  2. A **mobile device** (iOS or Android) with Bluetooth.
  3. A **Pulsoid account** with a `BRO plan` subscription.
  4. A [supported heart rate monitor](https://www.blog.pulsoid.net/monitors?from=faq), for example an Apple Watch SE/9/10/ULT.
  5. **VRChat**, with OSC enabled.

<br>

> [!IMPORTANT]  
> A `BRO plan` subscription and a compatible heart rate monitor with BLE support are both required. MagicChatbox users get **15% off** the BRO Plan — see [Unlock a 15% Discount on Pulsoid's BRO Plan](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Unlock-a-15%25-Discount-on-Pulsoid's-BRO-Plan).

<br>

---

## `How do I install it?`

- Work through these steps once, and the connection stays set up afterwards.

  1. **Download and install MagicChatbox** from the [GitHub page](https://github.com/BoiHanny/vrcosc-magicchatbox).
  2. **Create a Pulsoid account** and subscribe to the [BRO plan](https://pulsoid.net/pricing).
  3. **Enable OSC in VRChat** — follow this [YouTube guide](https://www.youtube.com/watch?v=OHjN_q6RqGY&t=80s).
  4. **Download the Pulsoid mobile app** for [iOS](https://pulsoid.net/s/ios-app) or [Android](https://play.google.com/store/apps/details?id=com.pulsoid.swung).
  5. **Connect your heart rate device** — sign in to Pulsoid on the mobile app and pair your device so it starts transmitting.
  6. **Approve the Internet Access permission** — the first time you enable **Heart Rate** in the Integrations tab, MagicChatbox asks for the 🌐 **Internet Access** permission.

<br>

> [!IMPORTANT]  
> Heart rate cannot connect until the 🌐 **Internet Access** permission is approved. If you declined it, the integration switches itself back off. You can grant it again under **Options → Privacy**.

<br>

---

## `How do I connect Pulsoid to MagicChatbox?`

- There are two ways to authorize. The automatic route is recommended; use the manual route if the browser handoff does not work on your machine.

<br>

### Automatic setup

  1. In MagicChatbox, go to **Options → Pulsoid Heart Rate Options** and click **"Connect with Pulsoid"**. A browser window opens.

<img alt="Connect with Pulsoid button" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/6f551dda-6daa-4554-a29c-3f9d3bc33e43" />

  2. Log in to your Pulsoid account with an active BRO subscription and click **"Authorize app"**.

<img alt="Authorize app screen" src="https://github.com/user-attachments/assets/6a57c498-dddd-4e38-a741-969ef84ff526" />

  3. Close the browser and return to MagicChatbox. It should now read **"Connected with Pulsoid"**.

<img alt="Connected with Pulsoid" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/faa5f37d-5a2d-47c3-863d-4a1a2378ed74" />

  4. Make sure your heart rate device is connected to your Pulsoid account.

<br>

### Manual setup

  1. Go to **Options → Pulsoid Heart Rate Options** and select **"Manual web authorization"**.

<img alt="Manual web authorization" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/a1f90510-fdbe-4239-afbe-6b0e3afee61b" />

  2. Click **"Start web authentication with Pulsoid"**.

<img alt="Start web authentication" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/2e1a03d8-7133-48b2-b445-f873eb70afdb" />

  3. After logging in and authorizing, you are redirected to a page showing an authorization token.

<img alt="Authorization token page" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/46a04ec3-e745-41ba-bd8c-67a7ea91b604" />

  4. Copy the token, paste it into MagicChatbox, and click **"Connect"**.

<img alt="Paste token and connect" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/ca125596-8c42-4a5d-a4ba-b9a173cea493" />

<br>

### Disconnecting

- To disconnect Pulsoid from MagicChatbox, click the red **"X"** button.

<img alt="Disconnect button" src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/783aeca9-330c-4c91-b95a-94014ec2a623" />

<br>

---

## `What can I customize?`

<img alt="Pulsoid Heart Rate Options" src="https://github.com/user-attachments/assets/11f3308b-9d7e-4e4f-b6d6-4e199930bb06" />

<br>

- The **Pulsoid Heart Rate Options** panel controls how your heart rate appears in the chatbox.

  1. **Prefix Icon** — show a custom icon in front of your heart rate.
  2. **Auto-Change Icons** — switch the icon automatically based on your current heart rate zone.
  3. **Pulsoid Stats** — show detailed data over a chosen time frame (for example 24 hours), including calories burned, average heart rate and recorded time.
  4. **Temperature Status** — show your body temperature status alongside the heart rate.
  5. **Heart Rate Trends** — show trend indicators for how your heart rate is changing over time.

<br>

---

## `What OSC parameters does it send?`

- MagicChatbox supports **Open Sound Control (OSC)**, so it can send live heart rate data to your VRChat avatar or any other OSC-compatible application. Which parameters are sent depends on the toggles you enable in the settings.

<br>

> [!IMPORTANT]  
> **Pulsoid to OSC** must be enabled, or nothing at all is sent. In the table below, "Always" means *whenever Pulsoid to OSC is on* — with that toggle off, not even `isHRConnected` is transmitted.

<br>

| Parameter Address | Type | Description | Available When |
| ------------- | ------------- | ------------- | ------------- |
| `/avatar/parameters/isHRConnected` | bool | Whether the heart rate connection to Pulsoid is active. | Always |
| `/avatar/parameters/isHRActive` | bool | Whether the heart rate device is currently active (online). | Always |
| `/avatar/parameters/isHRBeat` | bool | Whether a new heart rate beat has been received. | Always |
| `/avatar/parameters/HRPercent` | float | Heart rate as a percentage of the maximum value (255 BPM). | Always |
| `/avatar/parameters/FullHRPercent` | float | Full heart rate percentage normalized between -1 and 1. | Always |
| `/avatar/parameters/HR` | int | Current heart rate in beats per minute (BPM). | Always |
| `/avatar/parameters/onesHR` | int | Ones digit of the heart rate value. | `Disable Legacy OSC Support` is False |
| `/avatar/parameters/tensHR` | int | Tens digit of the heart rate value. | `Disable Legacy OSC Support` is False |
| `/avatar/parameters/hundredsHR` | int | Hundreds digit of the heart rate value. | `Disable Legacy OSC Support` is False |
| `/avatar/parameters/MCB_Heartrate_Hot` | bool | Heart rate is above the high-temperature threshold. | `Sent MCB Heartrate Info` is True |
| `/avatar/parameters/MCB_Heartrate_Sleepy` | bool | Heart rate is below the low-temperature threshold. | `Sent MCB Heartrate Info` is True |
| `/avatar/parameters/MCB_Heartrate_TrendUp` | bool | An upward trend in heart rate. | `Sent MCB Heartrate Info` is True and Heart Rate Trends enabled |
| `/avatar/parameters/MCB_Heartrate_TrendDown` | bool | A downward trend in heart rate. | `Sent MCB Heartrate Info` is True and Heart Rate Trends enabled |
| `/avatar/parameters/MCB_Heartrate_Min` | int | Minimum heart rate over the selected time frame. | `Sent MCB Heartrate Info` is True and Legacy is False |
| `/avatar/parameters/MCB_Heartrate_Max` | int | Maximum heart rate over the selected time frame. | `Sent MCB Heartrate Info` is True and Legacy is False |
| `/avatar/parameters/MCB_Heartrate_Avg` | int | Average heart rate over the selected time frame. | `Sent MCB Heartrate Info` is True and Legacy is False |
| `/avatar/parameters/MCB_Heartrate_Min_Ones` | int | Ones digit of the minimum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Min_Tens` | int | Tens digit of the minimum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Min_Hundreds` | int | Hundreds digit of the minimum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Max_Ones` | int | Ones digit of the maximum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Max_Tens` | int | Tens digit of the maximum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Max_Hundreds` | int | Hundreds digit of the maximum heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Avg_Ones` | int | Ones digit of the average heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Avg_Tens` | int | Tens digit of the average heart rate. | `Sent MCB Heartrate Info Legacy` is True |
| `/avatar/parameters/MCB_Heartrate_Avg_Hundreds` | int | Hundreds digit of the average heart rate. | `Sent MCB Heartrate Info Legacy` is True |

<br>

> [!NOTE]  
> **Parameter types:** `bool` is a true or false value, `float` is a floating-point number, and `int` is a whole number.
>
> **Every `MCB_Heartrate_*` parameter also needs Pulsoid Stats data.** Besides the toggles listed above, these are only sent once statistics have loaded from Pulsoid. If stats are unavailable, Hot, Sleepy and the trend parameters never fire even with the toggle enabled.

<br>

---

## `How do I use the parameters on my avatar?`

- Once OSC is enabled, your avatar can react to your heart rate.

  1. **Enable OSC in VRChat** — follow the [YouTube guide](https://www.youtube.com/watch?v=OHjN_q6RqGY&t=80s).
  2. **Map the OSC parameters to avatar parameters** in Unity with the VRChat SDK, so your avatar can respond to heart rate changes.
  3. **Build your responses** around the values you receive.

<br>

- For example:

  1. **Heartbeat animation** — drive it from `/avatar/parameters/HR`.
  2. **Colour changes** — react to `/avatar/parameters/HRPercent`.
  3. **Trend indicators** — show rising or falling symbols using `/avatar/parameters/MCB_Heartrate_TrendUp` and `/avatar/parameters/MCB_Heartrate_TrendDown`.

<br>

---

## `What does each setting do?`

- The settings menu controls both the chatbox display and the OSC output.

<br>

### Display

  1. **Show Prefix Icon** — display a custom icon before your heart rate.
  2. **Auto-Change Icons** — switch icons automatically based on heart rate zones.
  3. **Show Temperature Status** — display body temperature alongside heart rate.
  4. **Show Heart Rate Trends** — enable trend indicators for heart rate changes.
  5. **Show BPM Suffix** — append "bpm" after the value.
  6. **Show Heart-Rate Title** — display a custom title before the value, optionally separated by a line break.

<br>

### Pulsoid stats

  1. **Enable Pulsoid Stats** — toggle detailed statistics.
  2. **Select Time Frame** — choose 24h, 7d or 30d.
  3. **Show Calories / Average / Maximum / Minimum / Recorded Time** — pick which metrics appear.
  4. **Hide Current Heart Rate** — hide the live value while stats are shown.
  5. **Place Trend Indicator Behind Stats** — move the trend indicator after the stats.

<br>

### OSC

  1. **Enable OSC Support** — activate OSC output.
  2. **Send Magic Info to OSC** — send the extra `MCB_Heartrate_*` parameters.
  3. **Send Legacy Heart Rate Info to OSC** — send the per-digit values.
  4. **Disable Legacy OSC Support** — turn off the older parameters for better performance.
  5. **Smooth OSC Heart Rate** — smooth the values sent over OSC, across a configurable number of updates.

<br>

### Smoothing and accuracy

  1. **Smooth Heart Rate to Chatbox** — smooth the displayed value across a configurable number of updates.
  2. **Heart Rate Adjustment** — offset the reading by a set number of BPM.
  3. **Enable Heart Rate Offline Check** — mark the heart rate as offline if it has not changed within a set number of seconds.
  4. **Max Heart Rate / Max Overflow** — compress every reading above **Max Heart Rate** into a narrow band on top of it, no wider than **Max Overflow**.

<br>

> [!CAUTION]  
> **Max Heart Rate changes the numbers other people see.** With it enabled, anything above the threshold is compressed rather than shown as measured — a real 180 BPM is reported as something just above your maximum. This applies to the chatbox *and* to everything sent over OSC. Leave it off if you want your true heart rate displayed.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
