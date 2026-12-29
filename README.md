# Nazha Free Lavalink

> Free public Lavalink v4 node, Cloudflare-protected and ready for Discord music bots.

[![Lavalink v4](https://img.shields.io/badge/Lavalink-v4-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://github.com/lavalink-devs/Lavalink)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

---

## Node Details

| Node | Host | Port | Secure | Password |
|------|------|------|--------|----------|
| **Nazha Free** | `lavalink.nazha.bond` | `443` | Yes (`true`) | `https://discord.gg/rHk2CTJpcM` |

### WebSocket / REST Endpoint

```
wss://lavalink.nazha.bond/
```

> **Tip:** For Lavalink v4, point your client at `wss://lavalink.nazha.bond/` (path `/` maps to `/v4/websocket`).

---

## Supported Sources & Features

YouTube, Spotify, Apple Music, SoundCloud, Deezer, Tidal, Amazon Music, Yandex Music, Gaana, JioSaavn, Pandora, Bandcamp, Qobuz, Last.fm, Shazam, Eternalbox, Genius, HTTP + all V4 filters (Equalizer, Karaoke, Timescale, Tremolo, Vibrato, Distortion, Rotation, ChannelMix, LowPass) and Lyrics (Lrclib / Deezer / Genius / Netease).

---

## Quick Start

### lavalink-client (TypeScript / JS)

```ts
import { LavalinkManager } from "lavalink-client";

const lavalink = new LavalinkManager({
  nodes: [
    {
      id: "nazha-main",
      host: "lavalink.nazha.bond",
      port: 443,
      secure: true,
      authorization: "https://discord.gg/rHk2CTJpcM",
    },
  ],
  sendToShard: (guildId, payload) => client.guilds.cache.get(guildId)?.shard?.send(payload),
});
await lavalink.init(client.user.id);
```

### Wavelink (Python)

```python
import wavelink

node = wavelink.Node(
    uri="https://lavalink.nazha.bond:443",
    password="https://discord.gg/rHk2CTJpcM",
)
```

### Shoukaku (JS)

```js
const { Shoukaku, Connectors } = require("shoukaku");
const shoukaku = new Shoukaku(new Connectors.DiscordJS(client), [
  {
    name: "Nazha",
    url: "lavalink.nazha.bond:443",
    auth: "https://discord.gg/rHk2CTJpcM",
    secure: true,
  },
]);
```

### Erela.js (JS)

```js
const manager = new Manager({
  nodes: [
    {
      host: "lavalink.nazha.bond",
      port: 443,
      password: "https://discord.gg/rHk2CTJpcM",
      secure: true,
    },
  ],
});
```

---

## FAQ

**Is this really free?** Yes — community-funded public node. Please keep usage reasonable.

**Does `/v4/loadtracks` work?** Yes, full REST API is available on `https://lavalink.nazha.bond` with the same password.

**Need support?** Join our Discord: `https://discord.gg/rHk2CTJpcM`

---

## Fair-Use Notice

Please do not flood or abuse the node with fake players or spam queries. Abusive IPs/traffic are filtered at the Cloudflare edge so legitimate bots stay smooth.

---

## License

Everything in this repo is under the [MIT License](LICENSE).
