<html>
<body>
<!--StartFragment--><html><head></head><body><h1>MagicChatbox Pulsoid Heart Rate and OSC Integration Guide</h1>
<p>The <strong>Pulsoid Heart Rate</strong> feature in MagicChatbox allows you to display your heart rate in real-time, fully integrated with Pulsoid. It’s compatible with a range of smartwatches and fitness trackers, such as <strong>Apple Watch</strong>, <strong>Garmin</strong>, and <strong>Fitbit</strong>, ensuring you have seamless heart rate monitoring while you are in VR or desktop mode.</p>
<p><img src="https://github.com/user-attachments/assets/974cc624-ab38-4870-95e9-80791acacf59" alt="Pulsoid Heart Rate Overview"></p>
<h2>Installation and Configuration</h2>
<h3><strong>Requirements:</strong></h3>
<ul>
<li><strong>MagicChatbox</strong> application</li>
<li><strong>Mobile device</strong> (iOS or Android) with Bluetooth</li>
<li><strong>Pulsoid account</strong> with a 'BRO plan' subscription</li>
<li><a href="https://www.blog.pulsoid.net/monitors?from=faq">Supported heart rate monitor device</a> (e.g., Apple Watch SE/9/10/ULT)</li>
<li><strong>VRChat</strong></li>
</ul>
<h3><strong>Installation Steps:</strong></h3>
<ol>
<li>
<p><strong>Download and Install MagicChatbox:</strong></p>
<ul>
<li>Obtain the MagicChatbox application from its official <a href="https://github.com/BoiHanny/vrcosc-magicchatbox">GitHub page</a>.</li>
</ul>
</li>
<li>
<p><strong>Create a Pulsoid Account and Subscribe to the 'BRO plan':</strong></p>
<ul>
<li>Visit <a href="https://pulsoid.net/">Pulsoid</a> to sign up and subscribe to the '<a href="https://pulsoid.net/pricing">BRO plan</a>'.</li>
</ul>
</li>
<li>
<p><strong>Enable OSC in VRChat:</strong></p>
<ul>
<li>Follow the <a href="https://www.youtube.com/watch?v=OHjN_q6RqGY&amp;t=80s">YouTube guide</a> to enable OSC for integration with VRChat.</li>
</ul>
</li>
<li>
<p><strong>Download the Pulsoid Mobile App:</strong></p>
<ul>
<li>Available for <a href="https://pulsoid.net/s/ios-app">iOS</a> or <a href="https://play.google.com/store/apps/details?id=com.pulsoid.swung">Android</a>.</li>
</ul>
</li>
<li>
<p><strong>Connect Your Supported Heart Rate Device:</strong></p>
<ul>
<li>Sign into your Pulsoid account on the mobile app and connect your supported device to start transmitting data.</li>
</ul>
</li>
</ol>
<blockquote>
<p><strong>Note:</strong> A 'BRO plan' subscription and a compatible heart rate monitor with BLE support are required.</p>
</blockquote>
<h2>Connecting Pulsoid to MagicChatbox</h2>
<h3><strong>Automatic Setup</strong></h3>
<ol>
<li>
<p><strong>Connect via MagicChatbox:</strong></p>
<ul>
<li>In MagicChatbox, navigate to <strong>Options &gt; Pulsoid Heart Rate Options</strong> and click on <strong>"Connect with Pulsoid"</strong>. This action will open a new browser window.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/6f551dda-6daa-4554-a29c-3f9d3bc33e43" alt="Connect with Pulsoid"></p>
</li>
<li>
<p><strong>Authorize the Application:</strong></p>
<ul>
<li>Log into your Pulsoid account with an active BRO subscription and click on <strong>"Authorize app"</strong>.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/6b596ca9-9ea4-4204-833c-55738ec5f251" alt="Authorize App"></p>
</li>
<li>
<p><strong>Confirmation:</strong></p>
<ul>
<li>Once authorized, close the browser and return to MagicChatbox. It should now display <strong>"Connected with Pulsoid"</strong>.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/faa5f37d-5a2d-47c3-863d-4a1a2378ed74" alt="Connected with Pulsoid"></p>
</li>
<li>
<p><strong>Ensure Device Connection:</strong></p>
<ul>
<li>Make sure your heart rate device is connected to your Pulsoid account.</li>
</ul>
</li>
</ol>
<h3><strong>Manual Setup</strong></h3>
<ol>
<li>
<p><strong>Initiate Manual Authorization:</strong></p>
<ul>
<li>Navigate to <strong>Options &gt; Pulsoid Heart Rate Options</strong> in MagicChatbox and select <strong>"Manual web authorization"</strong>.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/a1f90510-fdbe-4239-afbe-6b0e3afee61b" alt="Manual Web Authorization"></p>
</li>
<li>
<p><strong>Start Web Authentication:</strong></p>
<ul>
<li>Click <strong>"Start web authentication with Pulsoid"</strong>.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/2e1a03d8-7133-48b2-b445-f873eb70afdb" alt="Start Web Authentication"></p>
</li>
<li>
<p><strong>Authorize and Obtain Token:</strong></p>
<ul>
<li>After logging in and authorizing in the new browser window, you'll be redirected to a page showing an authorization token.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/46a04ec3-e745-41ba-bd8c-67a7ea91b604" alt="Authorization Token"></p>
</li>
<li>
<p><strong>Connect Using Token:</strong></p>
<ul>
<li>Copy this token, paste it into MagicChatbox, and click <strong>"Connect"</strong>.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/ca125596-8c42-4a5d-a4ba-b9a173cea493" alt="Paste Token and Connect"></p>
</li>
<li>
<p><strong>Disconnecting Pulsoid:</strong></p>
<ul>
<li>To disconnect Pulsoid from MagicChatbox, click the red <strong>"X"</strong> button.</li>
</ul>
<p><img src="https://github.com/BoiHanny/vrcosc-magicchatbox/assets/114599052/783aeca9-330c-4c91-b95a-94014ec2a623" alt="Disconnect Pulsoid"></p>
</li>
</ol>
<h2>Pulsoid Heart Rate Options</h2>
<p><img src="https://github.com/user-attachments/assets/11f3308b-9d7e-4e4f-b6d6-4e199930bb06" alt="Pulsoid Heart Rate Options"></p>
<h3><strong>Customization Features:</strong></h3>
<ol>
<li>
<p><strong>Prefix Icon</strong></p>
<ul>
<li>Choose to display a custom prefix icon in front of your heart rate to personalize your display.</li>
</ul>
</li>
<li>
<p><strong>Auto-Change Icons</strong></p>
<ul>
<li>Automatically change the heart rate icons based on your current heart rate zone.</li>
</ul>
</li>
<li>
<p><strong>Pulsoid Stats</strong></p>
<ul>
<li>Enable Pulsoid Stats to show detailed heart rate data over a specific time frame. Select the period (e.g., 24 hours), and choose to display metrics like calories burned, average heart rate, and recorded times during your session.</li>
</ul>
</li>
<li>
<p><strong>Temperature Status</strong></p>
<ul>
<li>Show your body temperature status in addition to heart rate, providing more detailed data.</li>
</ul>
</li>
<li>
<p><strong>Heart Rate Trends</strong></p>
<ul>
<li>Display trend indicators to show how your heart rate is changing over time, helping you keep track of your heart rate trends.</li>
</ul>
</li>
</ol>
<h2>Open Sound Control (OSC) Integration</h2>
<p>MagicChatbox now includes support for <strong>Open Sound Control (OSC)</strong>, enabling enhanced communication between MagicChatbox and other applications or avatars that support OSC. This integration allows you to send real-time heart rate data and related statistics to your VRChat avatar or other OSC-compatible platforms.</p>
<h3>OSC Parameters Overview</h3>
<p>Depending on your settings in the <strong>Pulsoid Heart Rate Options</strong>, MagicChatbox can send various OSC parameters. These parameters can be used to trigger animations, visual effects, or other responses in your avatar based on your heart rate data.</p>
<h3>OSC Parameters Table</h3>
<p>Below is a comprehensive table of OSC parameters available in MagicChatbox. The availability of certain parameters depends on the toggles enabled in the settings menu.</p>

Parameter Address | Type | Description | Available When
-- | -- | -- | --
/avatar/parameters/isHRConnected | bool | Indicates whether the heart rate connection to Pulsoid is active. | Always available.
/avatar/parameters/isHRActive | bool | Indicates whether the heart rate device is currently active (online). | Always available.
/avatar/parameters/isHRBeat | bool | Indicates if a new heart rate beat has been received. | Always available.
/avatar/parameters/HRPercent | float | Heart rate as a percentage of the maximum value (255 BPM). | Always available.
/avatar/parameters/FullHRPercent | float | Full heart rate percentage normalized between -1 and 1. | Always available.
/avatar/parameters/HR | int | Current heart rate in beats per minute (BPM). | Always available.
/avatar/parameters/onesHR | int | Ones digit of the heart rate value. | Available when Disable Legacy OSC Support is False.
/avatar/parameters/tensHR | int | Tens digit of the heart rate value. | Available when Disable Legacy OSC Support is False.
/avatar/parameters/hundredsHR | int | Hundreds digit of the heart rate value. | Available when Disable Legacy OSC Support is False.
/avatar/parameters/MCB_Heartrate_Hot | bool | Indicates if the heart rate is above the high-temperature threshold. | Available when Sent MCB Heartrate Info is True.
/avatar/parameters/MCB_Heartrate_Sleepy | bool | Indicates if the heart rate is below the low-temperature threshold. | Available when Sent MCB Heartrate Info is True.
/avatar/parameters/MCB_Heartrate_TrendUp | bool | Indicates an upward trend in heart rate. | Available when Sent MCB Heartrate Info is True and Heart Rate Trends are enabled.
/avatar/parameters/MCB_Heartrate_TrendDown | bool | Indicates a downward trend in heart rate. | Available when Sent MCB Heartrate Info is True and Heart Rate Trends are enabled.
/avatar/parameters/MCB_Heartrate_Min | int | Minimum heart rate recorded over the selected time frame. | Available when Sent MCB Heartrate Info is True and Sent MCB Heartrate Info Legacy is False.
/avatar/parameters/MCB_Heartrate_Max | int | Maximum heart rate recorded over the selected time frame. | Available when Sent MCB Heartrate Info is True and Sent MCB Heartrate Info Legacy is False.
/avatar/parameters/MCB_Heartrate_Avg | int | Average heart rate over the selected time frame. | Available when Sent MCB Heartrate Info is True and Sent MCB Heartrate Info Legacy is False.
/avatar/parameters/MCB_Heartrate_Min_Ones | int | Ones digit of the minimum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Min_Tens | int | Tens digit of the minimum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Min_Hundreds | int | Hundreds digit of the minimum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Max_Ones | int | Ones digit of the maximum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Max_Tens | int | Tens digit of the maximum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Max_Hundreds | int | Hundreds digit of the maximum heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Avg_Ones | int | Ones digit of the average heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Avg_Tens | int | Tens digit of the average heart rate. | Available when Sent MCB Heartrate Info Legacy is True.
/avatar/parameters/MCB_Heartrate_Avg_Hundreds | int | Hundreds digit of the average heart rate. | Available when Sent MCB Heartrate Info Legacy is True.


<blockquote>
<p><strong>Parameter Types:</strong></p>
<ul>
<li><strong>Bool:</strong> Represents a true or false value.</li>
<li><strong>Float:</strong> Represents a floating-point number.</li>
<li><strong>Int:</strong> Represents an integer.</li>
</ul>
</blockquote>
<h2>Using OSC Parameters in VRChat</h2>
<p>To utilize the OSC parameters in VRChat, follow these steps:</p>
<ol>
<li>
<p><strong>Ensure OSC is Enabled in VRChat:</strong></p>
<ul>
<li>Follow the <a href="https://www.youtube.com/watch?v=OHjN_q6RqGY&amp;t=80s">YouTube guide</a> to enable OSC for your VRChat avatar.</li>
</ul>
</li>
<li>
<p><strong>Map OSC Parameters to Avatar Parameters:</strong></p>
<ul>
<li>Use Unity and the VRChat SDK to map the OSC parameters to your avatar's parameters. This allows your avatar to respond to changes in your heart rate, such as triggering animations or visual effects.</li>
</ul>
</li>
<li>
<p><strong>Customize Avatar Responses:</strong></p>
<ul>
<li>Depending on the OSC parameters received, you can create custom behaviors in your avatar. For example:
<ul>
<li><strong>Heartbeat Animation:</strong> Use the <code inline="">/avatar/parameters/HR</code> value to drive a heartbeat animation.</li>
<li><strong>Color Changes:</strong> Change the avatar's color based on <code inline="">/avatar/parameters/HRPercent</code>.</li>
<li><strong>Trend Indicators:</strong> Display upward or downward trend symbols using <code inline="">/avatar/parameters/HRTrendIndicator</code>.</li>
</ul>
</li>
</ul>
</li>
</ol>

<h2>Settings Menu Overview</h2>
<p>The Settings menu in MagicChatbox allows you to customize how your heart rate data is displayed and integrated with OSC. Below is an overview of the available settings and their functionalities.</p>
<h3><strong>Key Settings and Toggles:</strong></h3>
<ul>
<li><strong>Show Prefix Icon:</strong> Display a custom icon before your heart rate.</li>
<li><strong>Auto-Change Icons:</strong> Automatically switch icons based on heart rate zones.</li>
<li><strong>Enable Pulsoid Stats:</strong> Toggle detailed heart rate statistics.</li>
<li><strong>Show Temperature Status:</strong> Display body temperature alongside heart rate.</li>
<li><strong>Show Heart Rate Trends:</strong> Enable trend indicators for heart rate changes.</li>
<li><strong>Enable OSC Support:</strong> Activate OSC integration for sending heart rate data to VRChat or other OSC-compatible platforms.</li>
<li><strong>Send Magic Info to OSC:</strong> Send additional heart rate information such as trend indicators and statistics.</li>
<li><strong>Disable Legacy OSC Support:</strong> Improve performance by disabling older OSC parameters.</li>
<li><strong>Smooth Heart Rate to Chatbox:</strong> Apply smoothing to heart rate data before displaying.</li>
<li><strong>Heart Rate Adjustment:</strong> Adjust heart rate values by a specified BPM.</li>
<li><strong>Check for Offline Heart Rate:</strong> Mark heart rate as offline if unchanged for a set duration.</li>
<li><strong>Show BPM Suffix:</strong> Append "bpm" after the heart rate value.</li>
<li><strong>Show Heart-Rate Title:</strong> Display a custom title before the heart rate value.</li>
</ul>
<h3><strong>Detailed Settings Configuration:</strong></h3>
<h4><strong>Prefix Icon and Auto-Change Icons</strong></h4>
<ul>
<li><strong>Show Prefix Icon:</strong> Enable or disable the display of a prefix icon before the heart rate value.</li>
<li><strong>Auto-Change Icons:</strong> Enable or disable automatic changing of the prefix icon based on heart rate zones.</li>
</ul>
<h4><strong>Pulsoid Stats</strong></h4>
<ul>
<li><strong>Enable Pulsoid Stats:</strong> Toggle the display of detailed heart rate statistics.</li>
<li><strong>Select Time Frame:</strong> Choose the time frame for statistics (24h, 7d, 30d).</li>
<li><strong>Show Calories:</strong> Display calories burned.</li>
<li><strong>Show Average Heart Rate:</strong> Display average heart rate.</li>
<li><strong>Show Maximum Heart Rate:</strong> Display maximum heart rate.</li>
<li><strong>Show Minimum Heart Rate:</strong> Display minimum heart rate.</li>
<li><strong>Show Recorded Time:</strong> Display recorded duration over the selected time frame.</li>
<li><strong>Show Selected Time in Recorded Time:</strong> Show the selected time frame in the recorded duration.</li>
<li><strong>Hide Current Heart Rate:</strong> Hide the current heart rate when displaying stats.</li>
<li><strong>Place Trend Indicator Behind Stats:</strong> Position the trend indicator behind the stats display.</li>
</ul>
<h4><strong>OSC Integration</strong></h4>
<ul>
<li><strong>Enable OSC Support:</strong> Activate OSC integration to send heart rate data to VRChat or other OSC-compatible platforms.</li>
<li><strong>Send Magic Info to OSC:</strong> Enable sending additional heart rate information such as trend indicators and statistics.</li>
<li><strong>Send Legacy Heart Rate Info to OSC:</strong> Enable sending legacy heart rate information (digits) to OSC.</li>
<li><strong>Smooth OSC Heart Rate:</strong> Apply smoothing to heart rate data before sending to OSC.</li>
<li><strong>Smooth OSC Heart Rate Time Span:</strong> Number of heart rate updates to smooth for OSC.</li>
</ul>
<h4><strong>Heart Rate Smoothing and Adjustment</strong></h4>
<ul>
<li><strong>Smooth Heart Rate to Chatbox:</strong> Apply smoothing to heart rate data before displaying in Chatbox.</li>
<li><strong>Smooth Heart Rate Time Span:</strong> Number of heart rate updates to smooth for display.</li>
<li><strong>Heart Rate Adjustment:</strong> Adjust heart rate values by a specified BPM.</li>
</ul>
<h4><strong>Offline Heart Rate Check</strong></h4>
<ul>
<li><strong>Enable Heart Rate Offline Check:</strong> Enable offline heart rate detection.</li>
<li><strong>Unchanged Heart Rate Timeout (Seconds):</strong> Duration in seconds to consider heart rate as offline if unchanged.</li>
</ul>
<h4><strong>Additional Options</strong></h4>
<ul>
<li><strong>Show BPM Suffix:</strong> Append "bpm" after the heart rate value.</li>
<li><strong>Disable Legacy OSC Support:</strong> Disable legacy OSC support for improved performance.</li>
<li><strong>Show Heart-Rate Title:</strong> Display a custom title before the heart rate value.</li>
<li><strong>Heart-Rate Title Custom:</strong> Set the custom heart rate title.</li>
<li><strong>Separate Title with Enter:</strong> Separate the title and heart rate with an enter key.</li>
</ul>
<h2>Unlock a Permanent 15% Discount on Pulsoid's BRO Plan</h2>
<p>MagicChatbox users can take advantage of a <strong>15% discount</strong> on <strong>Pulsoid’s BRO Plan</strong>. This plan unlocks premium features and provides seamless integrations with VRChat and MagicChatbox.</p>
<h3><strong>How to Redeem Your Discount:</strong></h3>
<ol>
<li>
<p><strong>Visit the Promo Page:</strong></p>
<ul>
<li>Access your exclusive offer here: <a href="https://pulsoid.net/pricing?promo_campaign_id=613e3915-a6ba-40f1-a8d4-9ae68c433c6e">Pulsoid Promo Pricing</a></li>
</ul>
</li>
<li>
<p><strong>Purchase the BRO Plan:</strong></p>
<ul>
<li>Complete your purchase within <strong>24 hours</strong> of visiting the promo page to automatically apply the discount.</li>
</ul>
</li>
<li>
<p><strong>Enjoy Enhanced Features:</strong></p>
<ul>
<li>Unlock unique widgets, custom settings, and more with your new BRO Plan.</li>
</ul>
</li>
</ol>
<h3><strong>Key Details:</strong></h3>
<ul>
<li>This discount is valid for <strong>new subscriptions only</strong>.</li>
<li>The discount is available within <strong>24 hours</strong> after visiting the promo page.</li>
<li>If you've already purchased without the discount, you can cancel and resubscribe using the referral link after your trial period.</li>
</ul>
<h2>Conclusion</h2>
<p>MagicChatbox's integration with Pulsoid offers a comprehensive solution for real-time heart rate monitoring within both VR and desktop environments. With the added support for OSC, users can now extend their heart rate data's functionality, enabling dynamic interactions and visualizations in connected applications and avatars. By following this guide, you can set up, configure, and optimize your heart rate monitoring experience, ensuring you stay connected and in tune with your vitals during all your activities.</p>
<hr>
<p>For any further assistance or questions, please refer to the <a href="https://github.com/BoiHanny/vrcosc-magicchatbox">MagicChatbox GitHub Repository</a> or contact our support team.</p></body></html><!--EndFragment-->
</body>
</html>