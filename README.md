# 🍅 Pokedoro ⚡

**A Pokémon study buddy that lives on your desktop.** Start a focus timer, your partner trains beside you, and every break is free time to battle, cook and play together.

> 🎮 Fan-made, free, just for friends. Not an official Pokémon product.

<p align="center">
  <img src="pictures/partner.png" width="46%" alt="Your partner's page">
  <img src="pictures/battle.png" width="46%" alt="A battle on your break">
</p>

---

## ⬇️ Download

1. Go to **[Releases](../../releases/latest)**.
2. Download the file for your computer:
   - 🍎 **Mac:** `Pokedoro-mac.zip`
   - 🪟 **Windows:** `Pokedoro-windows.zip`
3. Unzip it and move Pokedoro to your Applications folder (Mac) or anywhere you like (Windows).

### 🍎 First time on a Mac

macOS doesn't know this app, so it needs two small things:

**1. Let it open.** If macOS says the app can't be opened, go to System Settings → Privacy & Security, scroll down and press **Open Anyway**. Or paste this in Terminal:

```bash
xattr -dr com.apple.quarantine /Applications/Pokedoro.app
```

**2. Let it see your windows** (only needed for the distraction feature). System Settings → Privacy & Security → Accessibility → switch **Pokedoro** on.

---

## 🔄 Updating (your progress is safe 💾)

Your save is **not inside the app**, so a new version never touches it.

1. Quit Pokedoro.
2. Download the newest release.
3. Drag the new app over the old one.
4. Open it. Your Pokémon, items and study hours are all still there.

> 🍎 Mac only: after each update, open Accessibility again, remove Pokedoro with the **–** button and add the new one. macOS treats every update as a new app.

<details>
<summary>📁 Where the save file lives (if you want your own backup)</summary>

- 🍎 Mac: `~/Library/Application Support/Godot/app_userdata/Pokedoro/save.json`
- 🪟 Windows: `%APPDATA%\Godot\app_userdata\Pokedoro\save.json`

Copy that file somewhere safe and you have a backup.
</details>

---

## ✨ What you can do

| | |
|---|---|
| 🍅 **Focus timer** | 10 to 90 minute sessions with breaks, daily goals and a calendar |
| 🐾 **Desktop partner** | Your lead Pokémon walks around your screen, reacts when you pet it, and gets cross if you open YouTube mid-session |
| ⚔️ **Free breaks** | Battle wild Pokémon and trainers, cook berries, or play, as much as you like until the break ends |
| 🔴 **Catch them all** | All 809 Pokémon from the first seven generations, each with its own lines |
| 🥚 **Eggs, a room, a trail** | Hatch eggs with focus minutes, decorate your corner, earn ranks from Bronze to Grandmaster |
| 📝 **Tasks and exams** | A to-do list that pays out rewards, and exam countdowns on your calendar |
| 🇰🇷 **한국어** | Switch the whole game to Korean in Settings → Language / 언어 |
| 🌿 **As much game as you want** | Study only, Cozy (no battles) or the full game |

<p align="center">
  <img src="pictures/timer.png" width="46%" alt="The timer">
  <img src="pictures/korean_break.png" width="46%" alt="The break screen in Korean">
</p>

---

## 🆕 What's new

See **[CHANGELOG.md](CHANGELOG.md)** for every version.

---

## 🐛 Found something odd?

Tell Jeremy what you did just before it happened, and which screen you were on. A screenshot helps a lot. 💛

---

## 💛 Credits

- Art: FireRed / LeafGreen sprite rips; animated sprites and item icons from the PokéRogue asset pack (CC BY-NC-SA, Pagefault Games and contributors); Mimikyu sheet by JoshR691; walking sprites from the PMD Sprite Collab (CC BY-NC 4.0).
- Names and data: PokéAPI.
- Pokémon © Nintendo / Game Freak / Creatures.

This is an unofficial, free, non-commercial fan project. It is not affiliated with or endorsed by Nintendo, Game Freak, Creatures or The Pokémon Company. No music is included.
