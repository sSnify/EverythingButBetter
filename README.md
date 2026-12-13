# ✨ EverythingButBetter

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Paper%201.21%2B-blue?style=for-the-badge&logo=minecraft" alt="Platform" />
  <img src="https://img.shields.io/badge/Java-25%2B-orange?style=for-the-badge&logo=openjdk" alt="Java" />
  <img src="https://img.shields.io/badge/Style-Vanilla%2B%20RPG-purple?style=for-the-badge" alt="Style" />
  <img src="https://img.shields.io/badge/Customizable-100%25%20YAML-yellow?style=for-the-badge" alt="Fully Customizable" />
  <img src="https://img.shields.io/badge/Resource%20Pack-Not%20Required-brightgreen?style=for-the-badge" alt="No Resource Pack" />
</p>

> **Vanilla Minecraft mechanics, rebuilt into fully customizable RPG progression loops—without bloat, custom clients, or mandatory resource packs.**

---

## 🎯 The "*ButBetter" Philosophy

Vanilla Minecraft has several mechanics that players either AFK or treat as mindless chores—fishing, mining, farming, foraging. **EverythingButBetter** is a collection of focused, standalone Paper plugins that each overhaul **one** mechanic from the ground up while staying faithful to survival gameplay:

1. **100% Customizable to Your Liking:** Every plugin is completely config-driven. Add, remove, or rebalance custom tools, mobs, drops, XP thresholds, crafting recipes, spawn chances, particles, and GUI elements directly in clean YAML files—no coding required.
2. **No Mandatory Resource Packs:** Everything uses native Minecraft items, particles, custom head textures, BossBars, and `PersistentDataContainer` tags.
3. **Survival-First Progression:** Earn skill XP by playing, unlock new tiers, fight encounters, and craft upgrades using real drops—or tailor everything for custom SkyBlock, RPG, or SMP servers.
4. **Drop-In Performance:** Asynchronous data persistence, zero chunk-scanning lag loops, and optional `PlaceholderAPI` hooks.

---

## 📦 Plugins in the Suite

| Plugin | Status | Focus | Highlights |
|---|---|---|---|
| **[FishingButBetter](https://github.com/sSnify/FishingButBetter)** | ✅ Released (`v2.1.0`) | Fishing & Sea Combat | 20 customizable levels, craftable custom rods, off-hand baits, tiered sea creatures & bosses with live BossBars, GUI compendium, PlaceholderAPI |
| **MiningButBetter** | 🚧 Planned | Mining & Cave Encounters | Custom ore veins, mining fortune/heat mechanics, craftable drills/pickaxes, deep-slate mini-bosses |
| **FarmingButBetter** | 🚧 Planned | Crops & Harvest Progression | Soil fertility, golden/mutated harvests, craftable watering cans & hoes, pest encounters |
| **[ForagingButBetter](https://github.com/sSnify/ForagingButBetter)** | ✅ Released (`v1.0.0`) | Woodcutting & Forest Lore | Timber mastery levels, tree-feller custom axes, rare sap/amber drops, ancient forest guardian encounters |

---

## 🎣 Flagship Plugin: FishingButBetter

**FishingButBetter** turns passive fishing into an active, fully configurable PvE progression loop:
* **Custom Craftable Rods:** Progress from the *Tide Rod* up to the *Legendary Acid Rod* using sea creature drops—or add your own rods and recipes in `rods.yml`.
* **Off-Hand Bait System:** Craft *Worm Bait*, *Squid Bait*, *Leviathan Lure*, and *Abyssal Chum* (or create custom baits in `baits.yml`) for bite speed, encounter chances, and XP multipliers.
* **Tiered Sea Creatures:** Hook *Sea Squids*, *Drowned Anglers*, *Reef Guardians*, *Acid Leviathans*, and the *Abyssal Hydra* boss—with configurable stats, gear, potion effects, drops, and BossBars in `seacreatures.yml`.
* **Interactive Menus:** Built-in `/fishing` GUI for level milestones, creature compendiums, and leaderboards, customizable in `fishing-gui.yml` and `levels.yml`.

👉 Read the full guide in **[FishingButBetter](https://github.com/sSnify/FishingButBetter#readme)**.

---

## ⚙️ Built for Server Owners

Every plugin in the **EverythingButBetter** suite is designed so you never feel locked into default values:
* Want a chill SMP balance with rare encounters or a fast-paced SkyBlock grind? Adjust rates and XP curves in seconds.
* Want to add 20 new custom creatures, axes, baits, or reward commands? Just append entries to the YAML configs and reload.

---

## 🤝 Contributing & Ideas

Have an idea for the next **"\*ButBetter"** overhaul? Open an issue with the `[Plugin Idea]` tag and describe:
1. Which vanilla mechanic feels boring or underused.
2. What the core progression loop should look like (XP → Unlocks → Gear → Rewards).
3. How it stays customizable and 100% playable in survival without resource packs.
