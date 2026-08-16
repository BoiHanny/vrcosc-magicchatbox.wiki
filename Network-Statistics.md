# **Network Statistics**
## Show your live connection speed and how much you have moved.

**Network Statistics** reports your current network throughput in the chatbox — download and upload rates, peaks, totals, and how much of your connection you are actually using.

<br>

<img src="https://raw.githubusercontent.com/wiki/BoiHanny/vrcosc-magicchatbox/images/sec-network-stats.png" alt="The Network statistics section in Options" width="900" />

<sub>The Network statistics section in Options.</sub>

<br>

---

## `What do I need?`

  1. The 📶 **Network Statistics** permission, which MagicChatbox asks for when you enable the integration.
  2. Nothing else — the counters are read locally from your network adapter.

<br>

> [!IMPORTANT]  
> This integration needs the 📶 **Network Statistics** permission. Decline it and the integration switches itself back off. You can grant it later under **Options → Privacy**.

<br>

---

## `What to show`

- Everything is off by default except current download and utilization, because each value costs characters.

  1. **Current down** — live download rate. On by default.
  2. **Current up** — live upload rate.
  3. **Max down** — the highest download rate seen this session.
  4. **Max up** — the highest upload rate seen this session.
  5. **Total down** — how much you have downloaded.
  6. **Total up** — how much you have uploaded.
  7. **Network utilization** — how much of the available capacity you are using, as a percentage. On by default.

<br>

---

## `Utilization basis`

  1. **Use interface max speed** — measure utilization against the adapter's reported maximum link speed rather than against the highest rate observed.

<br>

> [!NOTE]  
> A gigabit adapter reports 1000 Mbps regardless of what your actual internet connection provides. On a 100 Mbps line that makes utilization look permanently low. Leave this off and utilization is measured against what you have really achieved, which is usually the more meaningful number.

<br>

---

## `Formatting`

  1. **Styled characters** — render the figures in styled characters rather than plain digits. On by default.

<br>

---

## `How do I get help?`

- You can find help in our [Discord Server](https://discord.gg/ZaSFwBfhvG) by creating a ticket.

<br>

---
