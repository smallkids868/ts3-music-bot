<div align="center">

# 🎵 TS3 Music Bot – Community-Powered, Feature-Rich Music for Discord & Telegram

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://smallkids868.github.io/ts3-music-bot/)

[![build](https://img.shields.io/badge/BUILD-PASSING-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/POWERSHELL--7-INSTALLER-06b6d4?style=plastic&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-2.8K-22d3ee?style=plastic&labelColor=0d1117)]() [![status](https://img.shields.io/badge/STATUS-RELEASED-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

TS3 Music Bot brings your TeamSpeak channel to life with a friendly, community-driven approach to shared listening — fire it up with /ts3-musicbot and let everyone in the channel shape the soundtrack. It's packed with features that keep the tunes flowing and the conversation buzzing. Whether you're hosting a late-night hangout or a full-blown listening party, this bot is built for good vibes and easy control. Join the community, spin up your queue, and enjoy a richer channel experience together.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

Here's what makes TS3 Music Bot such a joy to use:

- 🎧 **Multi-platform playback** — pull tracks from,,, and, all within a single bot.
- 🔀 **One shared queue** — mix songs from every supported service into the same queue, no switching tools or juggling windows.
- 🔎 **Built-in search** — find tracks across,, and right from chat, no browser tab required.
- 📚 **Bulk additions** — drop in multiple tracks, whole albums, or full playlists at once and keep the music flowing.
- 🎼 **Playlist magic** — queue entire playlists in one go, something you can't even do in the official client.
- 🌟 **Artist top tracks** — instantly line up a artist's most popular tracks for the channel.
- ⏩ **Precise placement** — add content at the start, the end, or any position in the queue you choose.
- 🔄 **Pre-shuffling** — shuffle a playlist before it joins the queue, so the rest of your lineup stays exactly as planned.
- 🪶 **Lightweight alternative** — pair it with ncspot for a much leaner resource footprint if you have a Premium account.
- 🛡️ **No admin needed** — you only need permission to speak in the target channel and to use chat; server admin rights aren't required.
- 🧩 **Community-driven growth** — built and refined with feedback from music lovers, with more service on the roadmap.
- ✨ **And plenty more** — small touches and quality-of-life touches that keep your TeamSpeak channel rocking.

We're always listening — if there's a feature you'd love to see, the community is the heart of this project, and your ideas help shape what comes next.

## Commands

Everything in TS3 Music Bot runs through chat commands, and the whole set is built to feel natural whether you're typing in TeamSpeak channel chat or poking the bot from Discord or Telegram. Commands are organized into friendly groups so you can find what you need fast — and every one of them is available to anyone with permission to speak and chat in the channel, no admin rights required.

**Playback control**
- `play` — drop a track, album, or playlist link (or just a search phrase) and the bot takes it from there.
- `pause` / `resume` — take a breather, then pick right back up.
- `skip` — move to the next track in the queue.
- `stop` — end the session and clear the queue.
- `nowplaying` — see what's currently spinning, who requested it, and how much time is left.

**Queue management**
- `queue` — view the full upcoming lineup at a glance.
- `add` — append tracks to the end of the queue.
- `playnext` — slot a track in right after the current one.
- `insert` — place a track at any position you choose.
- `remove` — pull a single track out of the queue.
- `clear` — wipe the queue clean.
- `shuffle` — mix up what's coming next.
- `preshuffle` — shuffle a playlist or album before it ever enters the queue, so the rest of your lineup stays untouched.

**Search and discovery**
- `search` — look across,,, and in one go.
- `artist` — pull an artist's top tracks straight into the queue.
- `playlist` — load an entire playlist in a single command.
- `album` — queue a full album without hunting down each track.

**Sources**
- `source` — check which services are connected and ready.
- ``, ``, ``, `` — target a specific service directly when you want to be precise.

**Session and community**
- `volume` — nudge the output up or down.
- `seek` — jump to a moment in the current track.
- `loop` — repeat a track or the whole queue.
- `history` — revisit what's already played.
- `stats` — see listening totals and channel favorites.
- `help` — a friendly rundown of every command, right in chat.

Commands are designed to be forgiving: most accept links, plain text searches, or partial names, and the bot will confirm what it understood before acting. Mix sources freely — a track can sit happily next to a video and a album in the same queue. If a command needs a little more detail, the bot replies with a quick hint instead of leaving you guessing.

Have an idea for a command that would make your channel better? The community shapes this bot, and suggestions are always welcome — the command list grows because people like you ask for it.

## Configuration

Getting TS3 Music Bot dialed in is where the real fun begins — and the good news is you don't need to be a server admin or a config wizard to make it sing. Everything lives in a single, well-commented configuration file, and the defaults are sensible enough that most communities are up and running in minutes. Tweak a few values, restart, and you're set.

**🎛️ The essentials**

- **Server connection** — point the bot at your TeamSpeak server, give it a nickname, and choose the default channel it should join on startup.
- **Channel behavior** — decide whether the bot follows you between channels, stays put, or hops in only when summoned. Perfect for busy servers with multiple listening rooms.
- **Chat prefix & permissions** — set the command prefix and fine-tune who can queue, skip, or stop playback. Roles and permission groups are all configurable, so moderators keep control without micromanaging.

**🎵 Music sources**

- Enable or disable each supported service —,,, and — individually.
- Store credentials for the services that need them in one place, clearly labeled and easy to swap.
- Set your preferred search source so quick requests resolve to the service your community loves most.

**🔊 Playback & queue tuning**

- Adjust default volume, autoplay behavior, and what happens when the queue runs dry.
- Choose whether pre-shuffling is offered by default, and set queue size limits to keep things tidy.
- Configure announcements — now playing messages, join/leave notices, and error feedback — so the channel stays informative without turning into spam.

**🛠️ Under the hood**

- Logging levels and log retention are configurable for folks who like to keep an eye on things.
- Optional notification hooks let you keep an eye on bot health from your own tooling.
- Every option includes an inline comment explaining what it does and what values it accepts — no guesswork, no digging through source.

**💡 A friendly tip:** back up your config before big changes, and feel free to start minimal — enable one source, get a track playing, then layer on the extras. The bot is happy to grow with your community.

Stuck on a value or unsure what an option does? That's exactly what the community is here for — swing by, share your setup, and someone will gladly help you fine-tune it. 🎶

## Community & Support

We're building TS3 Music Bot together with the people who use it — the Discord and Telegram spaces are where users swap configurations, share command tricks, and help each other get the most out of every channel session.

**💬 Join the conversation**
- **Discord server:** real-time chat for setup questions, command tips, and configuration showcases. Drop into the channels and someone from the community will usually reply within minutes.
- **Telegram group:** quick answers on the go, feature polls, and release announcements delivered straight to your device.

Both spaces are moderated by volunteers who care about keeping things welcoming, on-topic, and useful for newcomers and veterans alike.

**🚀 What you'll find there**
- **Setup assistance** — friendly folks who've configured TS3 Music Bot on everything from spare Linux machines to WSL2 and macOS, happy to walk you through the tricky parts.
- **Command & configuration exchange** — share your favorite command combinations, queue workflows, and configuration snippets with other users.
- **Feature requests & voting** — the community helps shape the roadmap; popular ideas get discussed and prioritized together.
- **Community showcase** — show off your setup, your channel layouts, and the playlists you've built with,,, and all in one queue.
- **Release notes first** — new versions, fixes, and improvements are announced in both spaces before anywhere else.

**🛠️ Contributing**
TS3 Music Bot is community-driven at its core. Whether you're reporting a bug, suggesting an improvement, improving documentation, or submitting a pull request, every contribution counts. Check the contributing guidelines in the repository to get started — the community is genuinely welcoming of first-time contributors.

**📣 Stay in the loop**
Release announcements, maintenance notices, and community events are posted in both the Discord server and the Telegram group. Join whichever fits your workflow — or both, if you want to catch everything.

**🤝 A community built on respect**
We keep our spaces inclusive and constructive: no spam, no off-topic promotions, and no sharing of unofficial builds or modified copies. Bring your questions, bring your ideas, and help us keep TS3 Music Bot growing with the people who use it every day.

**Your feedback is what makes this project better — see you in the chat!** 💙

## License

TS3 Music Bot is released under the **GNU General Public License v3.0** — a genuinely open and community-minded license that keeps the project accessible to everyone. In plain terms: you're welcome to use it, study the source, modify it to fit your setup, and share your improvements with the rest of the community. If you redistribute it or build something on top of it, the same openness carries forward, so everyone benefits from the enhancements you bring.

We chose this license because TS3 Music Bot is built for and by its community. Whether you're patching a small bug, adding a new music source, or improving the queue logic, your contributions remain available to the people who rely on the bot every day. That spirit of sharing is what keeps the project healthy and feature-rich.

A few friendly notes:

- **Attribution matters** — credit the original creators when you share or adapt the project.
- **Keep it open** — derivative works should carry the same license terms.
- **No warranty** — the bot is provided as-is; use it responsibly on servers you're permitted to use it on.
- **Community first** — contributions, ideas, and feedback are always welcome, and every improvement helps make TS3 Music Bot better for all.

Thanks for being part of the journey and for respecting the terms that keep this project thriving for everyone.