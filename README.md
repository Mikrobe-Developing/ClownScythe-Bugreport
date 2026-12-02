# ClownPierce's Scythe 🩸

<p align="center">
  <a href="https://modrinth.com/mod/clownscythe">
    <img src="https://img.shields.io/badge/Modrinth-Download-1bd96a?style=for-the-badge&logo=modrinth&logoColor=white" alt="Download on Modrinth">
  </a>
  <a href="../../issues">
    <img src="https://img.shields.io/badge/GitHub-Report%20an%20Issue-181717?style=for-the-badge&logo=github&logoColor=white" alt="Report an issue">
  </a>
</p>

[![Platform](https://img.shields.io/badge/Platform-Fabric-dbd0b4?logo=fabric)](https://fabricmc.net)
[![Minecraft Version](https://img.shields.io/badge/Minecraft-1.20.1--1.20.6-green?logo=minecraft)](https://minecraft.net)

A **ClownPierce-themed Fabric mod** inspired by Doctor4t, adding a custom scythe, blood mechanics, custom enchantments, a boss dungeon, and more. Designed to pair with the official ClownPierce-themed texture pack.

---

## 🐛 Issues & Feedback

Found a bug, have an idea for an improvement, or want to suggest a new feature? Feel free to create an issue on GitHub!

[![GitHub Issues](https://img.shields.io/badge/GitHub-Create_an_Issue-black?logo=github)](../../issues/new)

Before creating an issue, please check whether someone has already reported the same problem or suggested the same idea.

### 🐞 Bug Reports
When reporting a bug, please include as much information as possible:

- **Description:** Clearly explain what happened.
- **Steps to Reproduce:** Describe how to trigger the bug step by step.
- **Expected Behavior:** Explain what you expected to happen.
- **Actual Behavior:** Explain what happened instead.
- **Versions:** Include your Minecraft version, mod version, and Fabric Loader version.
- **Logs & Screenshots:** Attach relevant crash reports, logs, or screenshots if available.

### 💡 Improvements & New Features
Have an idea for something that could make the mod better? Suggestions are always welcome!

Please include:
- **Description:** Explain your idea and how it would work.
- **Purpose:** Explain what problem it would solve or why it would be a good addition.
- **Details:** Include any additional information, examples, or suggestions that might help.

### 📝 How to Create an Issue
1. Open the [GitHub Issues page](../../issues).
2. Click **New Issue**.
3. Choose an appropriate issue template, if one is available.
4. Give your issue a clear and descriptive title.
5. Provide the relevant information using the guidelines above.
6. Submit your issue!

Please keep issues focused on one topic, provide as much detail as possible, and be respectful when sharing feedback. Every useful report and suggestion is appreciated!

---

## 🐛 What Can I Report?

You can use this repository to report issues related to any part of the mod.

<details>
<summary>⚔️ Gameplay and Combat</summary>

- The scythe deals incorrect damage.
- Lifesteal does not work as expected.
- Enemies are not pulled toward the player.
- Kill progression does not update correctly.
- Blood Aura abilities fail to unlock or activate.
- Blood Beam does not fire, deal damage, or transfer status effects correctly.
- Custom enchantments do not behave as intended.
- Cooldowns, health costs, or combat effects are incorrect.

</details>

<details> <summary>🏰 Dungeon and Boss</summary>

- The Blood Compass does not behave correctly.
- The dungeon fails to generate or generates incorrectly.
- Dungeon rooms, corridors, gates, or secret passages are broken.
- Enemy waves fail to start, progress, or finish.
- Dungeon progression becomes stuck.
- Dungeon state is lost after restarting the world or server.
- The Scythe Guardian fails to spawn, behaves incorrectly, or cannot be defeated.
- Boss attacks, phases, animations, or drops do not work correctly.
- Multiplayer dungeon progression behaves unexpectedly.

</details>

<details>
<summary>🎨 Client and Visual Issues</summary>

- HUD indicators display incorrect information.
- Particles are missing or appear in the wrong location.
- The boss model, texture, or animations render incorrectly.
- Advancement progress does not update.
- Notifications or tooltips are missing or incorrect.
- The game crashes when opening a screen or performing an action.

</details>

<details> <summary>⚙️ Configuration and Compatibility</summary>

- A configuration option does not work.
- Configuration values reset unexpectedly.
- The Mod Menu configuration screen fails to open.
- The mod conflicts with another mod.
- A dedicated server crashes or behaves incorrectly.
- The game crashes during startup, world loading, or gameplay.
</details>

If an issue is related to the mod, please report it even if you are unsure whether it is a bug.

<details><summary>🔍 Before Opening an Issue</summary>
Before submitting a new report, please take a moment to check the following.
  
1. **Search existing issues.** Someone else may have already reported the same problem.
2. **Check your mod version.** Make sure you're using a version intended for your Minecraft version.
3. **Verify your installation.** Confirm that Fabric Loader and Fabric API are installed correctly.
4. **Read the mod description.** Some mechanics have specific requirements, unlock conditions, or configurable behavior.
5. **Check your configuration.** A disabled feature or customized value may explain the behavior.
6. **Try to reproduce the issue.** If possible, repeat the same actions and see whether the bug happens again.
7. **Test without other mods if practical.** This can help identify compatibility conflicts.

You do not need to perform every troubleshooting step before reporting a serious issue. If the game crashes, a world becomes corrupted, or the problem prevents you from playing, please report it with the information you have available.
</details>

<details>
<summary>What to Include?</summary>

| Information | What to provide |
|---|---|
| Mod version | The exact ClownPierce's Scythe version |
| Minecraft version | Your exact Minecraft version |
| Mod loader | Fabric, including its version |
| Fabric API | Installed version |
| Java version | Java version used to launch Minecraft |
| Environment | Singleplayer, LAN, or dedicated server |
| Other mods | Other installed mods, especially those affecting combat, entities, world generation, or rendering |
| Steps to reproduce | The exact actions that trigger the problem |
| Expected behavior | What you thought should happen |
| Actual behavior | What happened instead |
| Logs | Relevant error messages, stack traces, or crash reports |
| Reproducibility | Whether the issue happens every time or only occasionally |

<details><summary>📂 Getting Your Minecraft Logs</summary>

Logs are particularly useful for diagnosing crashes, unexpected behavior, and compatibility problems.

Your latest Minecraft log is usually located at:

**Windows**
```text
%appdata%\.minecraft\logs\latest.log
```

**Linux**
```text
~/.minecraft/logs/latest.log
```

**macOS**
```text
~/Library/Application Support/minecraft/logs/latest.log
```

If you use a custom Minecraft launcher or game directory, your logs may be stored somewhere else. Check your launcher's instance settings.
</details>
</details>

---

## ⚙️ Requirements & Compatibility

- **Minecraft Version:** 1.20.1 – 1.20.6
- **Platform:** Fabric (Client & Server)
- **Dependencies:**
  - [![Fabric Loader](https://img.shields.io/badge/Fabric_Loader-Download-dbd0b4?logo=fabric)](https://fabricmc.net/) (0.14.22+) 
  - [![Fabric API](https://img.shields.io/badge/Fabric_API-Modrinth-00AF5C?logo=modrinth)](https://modrinth.com/mod/fabric-api)
  - Java 17+

- **Recommended:** [![Mod Menu](https://img.shields.io/badge/Mod_Menu-Modrinth-00AF5C?logo=modrinth)](https://modrinth.com/mod/modmenu)

---

## 📥 Installation

1. Install [Fabric Loader](https://fabricmc.net/).
2. Download [Fabric API](https://modrinth.com/mod/fabric-api).
3. Download the latest compatible version of [ClownPierce's Scythe](https://modrinth.com/mod/clownscythe).
4. Place the downloaded `.jar` files into your `.minecraft/mods` folder.
5. Launch Minecraft using the Fabric profile.

Make sure all installed versions are compatible with your Minecraft version.

---

## 🚀 Features

### ⚔️ The Clown's Scythe
* **Melee Combat:** Features 500 durability, pulls enemies toward you on hit, and includes lifesteal.
* **Dynamic Tooltip:** Tracks kill counts, progression, Blood Aura status, and Blood Beam data.

### 📈 Kill Progression & Blood Auras
* **Blood Aura I (50 Kills):** Grants Strength I, Speed I, Resistance I, and custom particles.
* **Blood Aura II (100 Kills):** Upgrades to Strength II, Speed II, Resistance I, and faster regeneration.

### 🔴 Blood Beam
* Right-click to fire a 20-block long projectile (14 damage, costs 1.5 hearts) that transfers your negative status effects (e.g., Poison, Wither) to the target.

### 📜 Custom Enchantments
* Includes scythe-exclusive enchantments such as **Bloodlust**, **Pull**, **Executioner**, **Crowd Reaper**, **Blood Mark**, and **Harvest Rush**.

---

## 🏰 The Clown Boss Dungeon

Find the **Blood Compass** in desert pyramids to locate an underground dungeon complex:
* **5 Themed Floors:** Fight through storage rooms, prison cells, labs, catacombs, and a final temple.
* **Bosses:** Face wave encounters culminating in the **Iron Warden** and the final multi-phase boss, the **Scythe Guardian** (500 HP).
* **Loot:** Rewards include the Clown's Scythe and pre-enchanted Netherite Armor.

---

## 🛠️ Configuration & Support

- **Config:** Customize settings via the in-game UI (**Mod Menu**) or edit `.minecraft/config/clownpierce.json`.
- **Bug Reports:** Please report bugs or suggest features via the [![GitHub Issues](https://img.shields.io/badge/GitHub-Issues-black?logo=github)](../../issues).
- **License:** [![CC BY-ND 4.0](https://img.shields.io/badge/License-CC--BY--ND--4.0-blue)](http://creativecommons.org/licenses/by-nc-nd/4.0/)
