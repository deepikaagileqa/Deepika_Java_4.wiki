# Battle Game — Project Wiki

Welcome to the wiki for **Battle Game** (`Global Rescue Mission`), a turn-based hero vs. villain combat web application built with HTML, CSS, and modular ES6 JavaScript.

## How to Run Locally

Because the application uses ES6 JavaScript modules (`import` / `export`), open it through a local HTTP server rather than double-clicking `index.html` directly (`file://`):

1. Clone or extract the repository so all files and folders remain in their original structure.
2. Open the project folder in **VS Code**.
3. Click **Go Live** (Live Server) in VS Code, or use any local HTTP server/extension.
4. Open `http://127.0.0.1:5500/index.html` in your browser.

---

## Project Structure

```text
battle-game/
├── index.html
├── assets/
│   └── audio/
│       ├── bgm.wav
│       ├── click.wav
│       ├── launch.wav
│       ├── attack.wav
│       ├── victory.wav
│       └── defeat.wav
├── css/
│   └── app.css
├── js/
│   ├── app.js
│   └── classes/
│       ├── AudioManager.js
│       ├── Fighter.js
│       ├── Gear.js
│       └── Suit.js
└── NOTES.md


Gameplay Flow
1. Step 1 — Rival Selection (setup phase):
• Choose your Hero (Captain Nova, Electra Storm, or Shadow Phoenix) and your Rival Villain (Dark Titan, Cyber Queen, or Venom Shadow).
• Preview the matchup and lock in rivals to move to the Armory.

2. Step 2 — Armory Loadout (armory phase):
• Select Rescue Gear (Energy Blade, Rescue Lance, or Power Hammer) and a Hero Suit (Stealth Suit, Titanium Suit, or Quantum Suit).
• A live loadout status banner at the top updates whenever you change your gear or suit, while the Battle journal stays hidden until combat begins.
• Click Start Fight to enter combat.

3. Combat & Outcome (fighting & finished phases):
• Take turns choosing Quick Strike, Heavy Surge, Overdrive Blast, or Defend.
• Damage is calculated using Gear.strike(), Suit.damageReduction(), Suit.setSuitEffectiveness(), and Fighter.takeDamage().
• Turn-by-turn actions are recorded in the Battle journal, and defeating an opponent opens the outcome summary with options to review the journal, rematch, or play again.

Architecture & Classes
• js/app.js: Coordinates match phases (setup, armory, fighting, finished), UI rendering, hit animations, damage popups, and turn execution.
• js/classes/Fighter.js: Represents heroes and villains with energy/HP, power, speed, and damage handling.
• js/classes/Gear.js: Handles weapon stats and strike damage calculations.
• js/classes/Suit.js: Handles armor protection, damage reduction, and suit effectiveness.
• js/classes/AudioManager.js: Manages background music and sound effects using .wav audio files with Web Audio synth fallbacks.
• css/app.css: Defines theme variables (:root), responsive layouts, character/gear/suit animations, and the Battle journal container.

Naming Conventions
• CSS Custom Properties & Classes: kebab-case (e.g., --surface-2, .choice-card, .journal-item)
• CSS Keyframes: camelCase (e.g., characterFloat, villainMenace, hitShake)
• JavaScript Variables, Methods & Functions: camelCase (e.g., executeMove, renderBattle, takeDamage, damageReduction)
• JavaScript Classes: PascalCase (Fighter, Gear, Suit, AudioManager)
• Constants & Asset Maps: UPPER_SNAKE_CASE (AUDIO_FILES, CHARACTER_SVGS, GEAR_SVGS, SUIT_SVGS, ATTACK_MODE_COMMENTS)
