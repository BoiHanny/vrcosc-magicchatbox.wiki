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

<br>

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

<br>

> <img width="646" height="470" alt="image" src="https://github.com/user-attachments/assets/01b84fe6-735c-4b9f-bf0c-c70bf6bcbc12" />


<br>

4. Locate your home Wi-Fi network.
5. Click on the **ⓘ** icon or anything related to showing more information.
6. Optional: If needed, click on **Show Advanced Information**.

<br>

> <img width="612" height="430" alt="quest-osc-step3" src="https://github.com/user-attachments/assets/bacc4355-eef8-4ea9-a37c-878dafcff350" />

<br>

7. Find and remember your headset’s **IPv4 address**.

<br>

> <img width="686" height="438" alt="ip quest_LI" src="https://github.com/user-attachments/assets/92d0d6ce-28a6-4b0d-9436-146e0acf9234" />

<br>

The IPv4 address usually looks similar to this:

<br>

```txt
192.168.x.x