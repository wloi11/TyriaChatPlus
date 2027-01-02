# Tyria Chat+ 1.0.0

<p align="center">
  <a href="https://github.com/wloi11/TyriaChatPlus/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-7A2EF7?style=for-the-badge&logo=github&logoColor=white" alt="Download the latest release">
  </a>
  <a href="https://raidcore.gg/gw2/addons/tyriachatplus">
    <img src="https://img.shields.io/badge/Nexus-Addon-1F8A70?style=for-the-badge" alt="Tyria Chat+ on Raidcore Nexus">
  </a>
</p>

A customizable chat window for Guild Wars 2, built as a [Raidcore Nexus](https://raidcore.gg/Nexus) addon. Free, community-made, and everything is optional: it starts simple and you turn on what you want.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-cover.png" alt="Tyria Chat+ overview" width="100%">
</p>

## Features

Everything here is optional.

### Tabs and filters

- Your own tabs (channels, name, colour, filter, sound) and pop-out windows.
- Unread counters, also while the chat is hidden, minimized or in indicators-only view.
- Copy one or many messages, search, pin, delete from your window.
- Your own rules: highlight, play a sound, hide or count as a mention based on words or people.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-2-tabs.png" alt="Tabs and filters" width="800">
</p>

### Friends and sounds

- Friends with their own colour, nickname, note and sound; mute anyone; anti-spam.
- 24 built-in sounds plus your own.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-3-friends.png" alt="Friends and sounds" width="800">
</p>

### Make it yours

- PNG, JPG or GIF backgrounds, themes, fonts, opacity and combat behaviour.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-1-themes.png" alt="Make it yours" width="800">
</p>

### Translator and AI

- Message translator (manual or automatic) and an AI assistant using your own key or a local model.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-4-translator.png" alt="Translator and AI" width="800">
</p>

### Event timers

- Event timers with alerts, your own events and routes.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-5-events.png" alt="Event timers" width="800">
</p>

### Trading Post and crafting

- Trading Post: prices, favourites with price alerts, shopping list, crafting, sales and gains.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-6-trading.png" alt="Trading Post and crafting" width="800">
</p>

### Notes, chat codes and more

- Chat codes: hover cards, search for waypoints, items, skills and traits.
- Notepad, timers, code book, groups around you, idle warning.
- Session summary and settings backup.
- Read a Twitch channel's chat; send selected messages to a Discord webhook.

<p align="center">
  <img src="https://raw.githubusercontent.com/wloi11/TyriaChatPlus/refs/heads/Assets/TyriaChatPlus-7-extras.png" alt="Notes, chat codes and more" width="800">
</p>

## Install

1. Install [Raidcore Nexus](https://raidcore.gg/Nexus).
2. In game, open the Nexus library, search for **Tyria Chat+** ([addon page](https://raidcore.gg/gw2/addons/tyriachatplus)) and install it. Or download `TyriaChatPlus.dll` from the [latest release](https://github.com/wloi11/TyriaChatPlus/releases/latest) and copy it into the Guild Wars 2 `addons` folder.
3. If you installed it manually, enable **Tyria Chat+** in Nexus.
4. On first run a window helps you install **Events: Chat** from the Nexus library. Without it no game messages arrive.
5. Hotkeys ship unbound: assign them, if you like, in the Nexus keybind options.

**Updating:** Nexus detects new versions published here. By hand: close the game and replace `TyriaChatPlus.dll`. Your settings are kept.

**Bugs and ideas:** open an [issue](https://github.com/wloi11/TyriaChatPlus/issues).

## Languages

18 included: English, Spanish, German, French, Portuguese, Italian, Dutch, Swedish, Danish, Norwegian, Finnish, Polish, Russian, Turkish, Catalan, Chinese, Japanese and Korean. Choose in Settings > General; "Automatic" follows Windows.

Translations were made with AI and have not been reviewed by native speakers. To fix one or add a language, drop a `code.tsv` file (for example `de.tsv`) into the addon's `languages` folder, following `translation-example/template.tsv`, and press "Reload languages".

Item, skill and place names come from the game, which only has them in English, Spanish, German and French.

## API key (optional)

Only needed for your own Trading Post data, inventory and completed world bosses. Create a **separate key** on the ArenaNet website with just the permissions you want: `account`, `tradingpost`, `inventories`, `characters`, `wallet`, `progression`.

## Privacy

The addon has no server of its own and collects nothing. It connects to:

| Service | When | What is sent |
|---|---|---|
| Official Guild Wars 2 API and icons | Names, prices, icons | Ids being looked up; your key if you add one |
| Guild Wars 2 Wiki | Event timers (once a day) and codes the API does not know (can be turned off) | The unknown code's number |
| MyMemory, Lingva, Apertium, LibreTranslate, DeepL or your AI | Only when translating (or with automatic translation on) | The text to translate |
| Your AI provider | Only if you set it up and ask | Your question and, if ticked, the latest messages |
| Discord and Twitch | Only if you set them up | What you choose to send; Twitch is read-only |

With automatic service switching on, a text being translated may reach any of the free public services. API keys and the Discord link are stored **unencrypted** in `settings.json`: do not share that file. Chat history is optional, stays on your PC and is also unencrypted.

## Game rules and limits

- It never types or sends anything into the game and automates no actions. To paste something, it is copied to the clipboard and you paste it.
- Tyria Chat+ does not read game memory, but **Events: Chat** (by another author), which it needs to receive the chat, does. ArenaNet does not officially approve third-party tools: use them at your own risk.
- Deleting and muting only affect your window.
- If a game or Events: Chat update changes something, messages may stop arriving until it is updated.
- Translation, AI and wiki lookups depend on third-party services that can fail or change.
- API data arrives a few minutes late; gains mix loot and purchases.
- It cannot know which friends are online or read the in-game group finder.
- The idle warning is an estimate: it does not know when the game will disconnect you.
- Timers are not kept after closing the game.
- The addon's code and translations were made with AI assistance.

## Credits

See [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt). Event timers are based on the [Guild Wars 2 Wiki](https://wiki.guildwars2.com/wiki/Event_timers) (GFDL 1.3), cross-checked with GW2 Timer (MIT).

Fan project, not affiliated with ArenaNet, NCSOFT or Raidcore. Guild Wars 2 and its names are trademarks of their owners.
