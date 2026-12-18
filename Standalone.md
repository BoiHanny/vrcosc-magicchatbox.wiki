> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **Standalone**
## Run MagicChatbox on a PC and send it to a Quest over your Wi-Fi.

<img width="1258" height="138" alt="Standalone setup" src="https://github.com/user-attachments/assets/e2ba8472-f2df-416e-a6de-7babccaeef0f" />

MagicChatbox is a Windows program, but VRChat does not have to be running on the same machine. Point it at your headset's address instead of your own PC and it will send the chatbox straight to a standalone **Quest** — no PCVR, no Link cable.

<br>

> [!NOTE]  
> The PC does not need to be powerful. Anything that can run MagicChatbox will do, including an old laptop sitting on a shelf.

<br>

---

## `What do I need?`

  1. **A Windows PC** to run MagicChatbox — a low-end laptop is fine.
  2. **A standalone headset**, such as a Meta Quest.
  3. **Both on the same Wi-Fi network.**

<br>

> [!IMPORTANT]  
> The PC and the headset must be on the **same network**. If your router separates its 2.4 GHz and 5 GHz bands into different networks, or has "client isolation" or a guest network switched on, they will not be able to reach each other.

<br>

---

## `Step 1 — Find your headset's IP address`

- On the headset:

  1. Open the **Settings** app.

     <img width="624" alt="Quest settings" src="https://github.com/user-attachments/assets/eb7d3c82-d9fa-426c-8d40-e4b83435f3b6" />

  2. Open **Wi-Fi**, and select the network you are connected to.

     <img width="646" alt="Wi-Fi network details" src="https://github.com/user-attachments/assets/01b84fe6-735c-4b9f-bf0c-c70bf6bcbc12" />

  3. Look for **Advanced** or **View more** if the details are hidden.

     <img width="612" alt="Advanced information" src="https://github.com/user-attachments/assets/bacc4355-eef8-4ea9-a37c-878dafcff350" />

  4. Write down the **IPv4 address**. It looks like `192.168.x.x`.

     <img width="686" alt="The headset's IP address" src="https://github.com/user-attachments/assets/92d0d6ce-28a6-4b0d-9436-146e0acf9234" />

<br>

> [!CAUTION]  
> Make sure this is the **headset's** address, not your PC's. Mixing the two up is the most common reason this guide does not work.

<br>

---

## `Step 2 — Turn OSC on in VRChat`

- In VRChat **on the headset**, open your settings, find **OSC**, and switch it on.

<br>

<img width="1067" alt="Enabling OSC in VRChat" src="https://github.com/user-attachments/assets/8abbebd9-bb9e-46b6-b3aa-30e18cc6d948" />

<br>

> [!IMPORTANT]  
> Nothing will appear without this, no matter how correct the rest of your setup is.

<br>

---

## `Step 3 — Point MagicChatbox at the headset`

  1. Open MagicChatbox on your PC.
  2. Go to **Options → App options**.
  3. Find **Where the text is sent**.
  4. Change **Address** from `127.0.0.1` to your headset's IP address.
  5. Leave **Port** at **9000**.

<br>

<img width="628" alt="The Address field in App options" src="https://github.com/user-attachments/assets/aee7f872-f955-46d1-a295-d1ea5de3870e" />

<br>

> [!TIP]  
> `127.0.0.1` means "this computer". Replacing it with the headset's address is the whole trick — everything else works exactly as it does on PCVR.

<br>

---

## `Step 4 — Test it`

  1. Make sure VRChat is running on the headset.
  2. Switch on an integration that always has something to say — **Time** is ideal.
  3. Check the **PREVIEW** panel on the Integrations tab shows your line.
  4. Look above your head in VRChat.

<br>

---

## `If nothing appears`

  | Check | What to look for |
  | ------------- | ------------- |
  | **The network** | PC and headset on the same Wi-Fi, not a guest network or a separate band. |
  | **The address** | It is the headset's IPv4 address, typed correctly, and the port is 9000. |
  | **VRChat** | OSC is on. Restart VRChat if you have just enabled it. |
  | **MagicChatbox** | At least one integration is switched on, and its **VR** chip is lit. |
  | **The firewall** | Allow MagicChatbox through Windows Firewall, and check your antivirus is not blocking local UDP. |

<br>

> [!TIP]  
> If the **PREVIEW** panel shows your line correctly, MagicChatbox is doing its job and the problem is on the network side — firewall or the wrong address.

<br>

---

## `Keeping it working`

- Home networks hand out addresses that change. If your chatbox stops appearing after a few days, your headset's IP has most likely moved. This happens after:

  1. Restarting your router.
  2. Reconnecting the headset to Wi-Fi.
  3. Switching networks.
  4. Restarting the headset.

<br>

- Repeat **Step 1** and **Step 3** with the new address.

<br>

> [!TIP]  
> To stop this happening at all, give your headset a **static** or **reserved** address in your router's settings — usually under *DHCP reservation*. Then the address never changes and you never have to touch this again.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
