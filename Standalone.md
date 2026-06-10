<img width="1258" height="138" alt="image" src="https://github.com/user-attachments/assets/e2ba8472-f2df-416e-a6de-7babccaeef0f" />

---

# 🔌 ``How to Set Up Standalone MagicChatbox``

# Full Standalone Setup Guide

This guide explains how to set up **MagicChatbox** for standalone VR usage, such as with an **Oculus/Meta Quest** headset.
### 
The goal is to make MagicChatbox send its information from your Windows device directly to your standalone VR headset through your local network.

---

<br>

## I. Preparations

Before starting, make sure you have the following:

<br>

- A working **Windows device**
  - For example, a low-end laptop or desktop PC
- A standalone VR headset
  - For example, Oculus Quest / Meta Quest
- The **MagicChatbox** software
- A working internet connection
- Your Windows device and VR headset connected to the **same Wi-Fi network**

<br>

> [!IMPORTANT]  
> Your PC and VR headset must be connected to the same network. Otherwise, MagicChatbox will not be able to send information to your headset.

<br>

---

<br>

## 1. Setup

Before we can create a standalone connection, a few things need to be prepared on your desktop, VR headset, and inside VRChat.

---

<br>

### Desktop Task

First, prepare MagicChatbox on your Windows device.

<br>

1. Download and install MagicChatbox from the [Releases section](https://github.com/BoiHanny/vrcosc-magicchatbox/releases).
2. Open the **MagicChatbox** software.
3. Go to the **Options** tab.
4. Open the **App-Options** sub-tab.

<br>

> <img width="867" height="460" alt="image" src="https://github.com/user-attachments/assets/81d8b84a-fb2d-43d3-97a2-488b58291d38" />


<br>

---

<br>

### VR Headset Task

Next, you need to find the local IPv4 address of your standalone headset.

<br>

1. Start your VR headset.
2. Open the **Settings** app.

<br>

> <img width="624" height="502" alt="quest-osc-step1" src="https://github.com/user-attachments/assets/eb7d3c82-d9fa-426c-8d40-e4b83435f3b6" />

<br>

3. Find and open your **Internet / Wireless-LAN / Wi-Fi** settings.
4. Locate your home Wi-Fi network.
5. Click on the **ⓘ** icon or anything related to showing more information.

<br>

> <img width="646" height="470" alt="image" src="https://github.com/user-attachments/assets/01b84fe6-735c-4b9f-bf0c-c70bf6bcbc12" />

<br>

6. Optional: If needed, click on **Show Advanced Information**.

<br>

> <img width="612" height="430" alt="quest-osc-step3" src="https://github.com/user-attachments/assets/bacc4355-eef8-4ea9-a37c-878dafcff350" />

<br>

7. Find and remember your headset’s **IPv4 address**.

The IPv4 address usually looks similar to this:

<br>

```txt
192.168.x.x
```

<br>

> <img width="686" height="438" alt="ip quest_LI" src="https://github.com/user-attachments/assets/92d0d6ce-28a6-4b0d-9436-146e0acf9234" />

<br>

> [!NOTE]  
> Make sure you save or remember this IPv4 address. You will need it later inside MagicChatbox.

<br>

---

<br>

### Game Task

Now you need to enable OSC inside VRChat.

<br>

1. Open **VRChat** on your standalone headset.
2. Open your VRChat settings.
3. Locate your [OSC Settings](https://youtu.be/o1BdsEYfXqE?si=sERWLjxV1Oo_FZpz&t=130).
4. Enable the **OSC Connection** setting.

<br>

> <img width="1067" height="337" alt="osc-enable" src="https://github.com/user-attachments/assets/8abbebd9-bb9e-46b6-b3aa-30e18cc6d948" />

<br>

> [!IMPORTANT]  
> OSC must be enabled inside VRChat. If OSC is disabled, MagicChatbox will not be able to send information into the game.

---

<br>

## 2. Initialization

After finishing the setup steps, MagicChatbox needs to know where it should send its information.

This means we have to replace the local target IP with the IPv4 address of your VR headset.

---

<br>

### MagicChatbox Configuration

1. Open the **MagicChatbox** software.
2. If you followed the previous steps, you should still be inside:
   - **Options**
   - **App-Options**

3. Find the field called **Local IP address**.

<br>

> <img width="628" height="145" alt="Bildschirmfoto 2026-06-10 um 10 12 33" src="https://github.com/user-attachments/assets/aee7f872-f955-46d1-a295-d1ea5de3870e" />

<br>

4. Replace the current value with the IPv4 address you copied from your VR headset earlier.

<br>

Example:

<br>

```txt
192.168.x.x
```

5. Save or apply the change if necessary.

<br>

---

<br>

## 3. Testing the Connection

After entering the headset IP address, you can test if the standalone connection works.

<br>

1. Make sure your VR headset is still connected to the same Wi-Fi network as your Windows device.
2. Make sure VRChat is open.
3. Make sure OSC is enabled in VRChat.
4. Activate one of the available MagicChatbox modules.
5. Check if the Chatbox output appears in-game.

<br>

> (Insert picture here: MagicChatbox module enabled)

<br>

If everything was set up correctly, MagicChatbox should now transmit information to your standalone VRChat session.

<br>

---

<br>

## 4. Troubleshooting

If MagicChatbox does not show anything in-game, check the following points:

<br>

### Check Your Network

- Make sure your Windows device and VR headset are connected to the same Wi-Fi.
- Make sure you entered the correct IPv4 address.
- Make sure the IPv4 address belongs to your VR headset, not your PC.

<br>

### Check VRChat

- Make sure VRChat is running on your standalone headset.
- Make sure OSC is enabled inside VRChat.
- Restart VRChat after enabling OSC if it still does not work.

<br>

### Check MagicChatbox

- Make sure MagicChatbox is running on your Windows device.
- Make sure you changed the **Local IP address** field to your headset’s IPv4 address.
- Make sure at least one module is enabled.
- Try restarting MagicChatbox after changing the IP address.

<br>

### Check Firewall

If the connection still does not work, your Windows firewall may be blocking the connection.

<br>

Try the following:

<br>

- Allow MagicChatbox through Windows Firewall.
- Restart MagicChatbox as administrator.
- Check if your antivirus software is blocking network communication.

<br>

---

<br>

## 5. Final Notes

Standalone support depends on your local network connection.

<br>

If your headset IP address changes, you may need to update the IP address inside MagicChatbox again.

<br>

This can happen after:

<br>

- Restarting your router
- Reconnecting your headset to Wi-Fi
- Switching networks
- Restarting the headset

<br>

Once everything is set correctly, MagicChatbox should work with standalone VRChat without needing PCVR.

<br>

---