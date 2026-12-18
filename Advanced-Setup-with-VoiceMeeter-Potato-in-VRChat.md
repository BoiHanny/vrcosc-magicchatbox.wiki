> [!NOTE]
> This page is for the **Classic app (0.9.x)**. Using MagicChatbox 1.1? See the [new app guides](Home).

# **VoiceMeeter Potato (advanced setup)**
## Use text to speech *and* your real microphone at the same time.

![VoiceMeeter Potato setup](https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/e9c1bf18-f1f7-4201-a793-d33f234ad4ae)

Optimise your audio routing in VRChat using VoiceMeeter Potato, alongside MagicChatbox TTS, Spotify and VoiceMod. This setup lets you manage several audio sources at once and control each of them independently.

<br>

> [!NOTE]  
> This is the guide to use when the [simple VB-Audio Cable setup](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/Play-TTS-Output-of-MagicChatbox-to-Main-Audio-Device-and-Microphone-in-VRChat-Using-VB-Audio-Cable-(Simple-Setup)) is not enough — most often because you want the room to hear your text to speech **and** your own voice without swapping devices.

<br>

---

#### 💻 **Requirements**:

*   VoiceMeeter Potato software
*   MagicChatbox application
*   VRChat
*   (Optional) VoiceMod and Spotify applications
*   (Optional) Virtual Desktop

# **Is this boring?** try the [Audio Wizardry Guide](https://github.com/BoiHanny/vrcosc-magicchatbox/wiki/The-Audio-Wizardry-Guide)

#### 🔧 **Installation and Configuration Steps**:

1.  **🔊 Setting Default Audio Devices**:
    
    *   Set VoiceMeeter VAIO3 as both your default system audio and microphone through your system’s sound settings.
2.  **🎙 Configuring Microphone**:
    
    *   Open VoiceMeeter Potato, and under the Hardware Input section, select the microphone you wish to use.
3.  **🔀 Virtual Cables Setup (Optional)**:
    
    *   If you have Virtual Cables A and B, go to your system’s volume mixer, select an application (e.g., Spotify), click on the output device and choose either Cable A or Cable B.
4.  **🔄 Alternative to Virtual Cables**:
    
    *   Utilize VoiceMeeter VAIO and AUX in a similar fashion to Cable A and B for routing audio.
5.  **🎧 Hardware Outputs Configuration**:
    
    *   In VoiceMeeter Potato, go to the Hardware Out section and select your hardware outputs such as speakers, headphones, and VR headset to avoid constantly changing your system audio settings. It's recommended to have VoiceMeeter open all the time for ease of access.
6.  **🎤 Routing Audio to VRChat**:
    
    *   Under the Hardware Input section, select B3 (VoiceMeeter VAIO3) for the sounds you wish to transmit through your microphone in VRChat.
7.  **📥 Configuring MagicChatbox TTS Output**:
    
    *   Open MagicChatbox, go to settings, find the TTS output dropdown menu, and select "VoiceMeeter Input (VB-Audio VoiceMeeter VAIO)" as the TTS output device.
8.  **🔊 Configuring VRChat Audio Settings**:
    
    *   Open VRChat, go to Settings > Audio & Voice. Under the Microphone section, click on "Change Device" and select "VoiceMeeter Output (VB-Audio VoiceMeeter VAIO)" as your microphone input.
9.  **🎚 Final Audio Routing**:
    
    *   In the Hardware Input and Virtual Input sections, select the output you desire to have audio from (A1 to A5); for instance, A1 for speakers, A2 for headphones, and A3 for VR headset.
10.  **🖥 Virtual Desktop Configuration (Optional)**:
    

*   If using Virtual Desktop, adjust the audio settings within the Virtual Desktop Streamer app to align with the audio routing set up in VoiceMeeter.
*   In the Virtual Desktop Streamer app, you might want to select (or unselect) 'Use virtual audio driver' based on your specific setup needs.
*   Utilize the 'mic pass-through' feature in the Virtual Desktop app if needed, to ensure microphone functionality.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
