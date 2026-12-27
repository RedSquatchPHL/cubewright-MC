# Cubewright on iPad

**Short version:** yes, it works. The iPad only runs Minecraft. The bridge (Node) has to run on another machine, such as your Windows PC or a small always-on host.

## Why this works

- Bedrock has a `/connect` (alias `/wsserver`) command that opens a WebSocket from the game to a server you name. It is part of Bedrock itself, so it is there on iPad too. It needs cheats on and operator permission. ([Microsoft Learn: wsserver](https://learn.microsoft.com/en-us/minecraft/creator/commands/commands/wsserver))
- Cubewright's bridge is the WebSocket server. The game connects out to it, the bridge sends commands back, and it reads your `!ai` chat.
- The iPad cannot run the bridge (no Node.js), so the bridge lives on your PC or a server.

## Limits to know about

- **Leaving Minecraft drops the connection.** iOS suspends the app when you switch away. Come back and type the `/connect` line again.
- **The bridge must be reachable from the iPad.** Same Wi-Fi as your PC, or a VPN to a server.
- **Unencrypted WebSocket.** The address is `ws://`, so keep it on your home network or a VPN, and use a password (`BRIDGE_TOKEN`).
- **Not verified on a real iPad by me.** The repo's own spec says `/connect` works on iOS Bedrock, and the docs above agree. I could not test it from this environment, so treat the first connect as the real test.

## Setup, running the bridge on your Windows PC

You need Node.js 20+ and Git on the PC, plus an AI key (a free [OpenRouter](https://openrouter.ai) key works).

### 1. Get the bridge on the PC

```sh
git clone https://github.com/redsquatchphl/cubewright-mc
cd cubewright-mc
npm install
```

### 2. Build the add-on and get it onto the iPad

This fork has no GitHub release, so build the pack yourself. In Git Bash:

```sh
npm run pack:addon
```

That makes `dist/Cubewright.mcpack` (it needs `zip`, which Git Bash may lack; if so, zip the contents of `addon/` so that `manifest.json` is at the top level, and rename the zip to `.mcpack`).

Get the file to the iPad with AirDrop, iCloud Drive, or email to yourself. Then:

1. Open it in **Files** (or Mail).
2. Tap it, then choose **Open in Minecraft** (or Share, then Minecraft).
3. Minecraft shows *successfully imported*.

([Microsoft: installing add-ons on iOS](https://learn.microsoft.com/en-us/minecraft/creator/documents/gettingstarted))

### 3. Turn it on in your world

1. In Minecraft on the iPad: edit your world.
2. **Cheats on**.
3. **Behavior Packs**, then activate **Cubewright**.
4. Under **Settings, General**, make sure *Require Encrypted WebSockets* is off. The bridge speaks plain `ws://`. If your version has no such toggle, skip this.

### 4. Start the bridge on the PC

Git Bash:

```sh
WS_HOST=0.0.0.0 BRIDGE_TOKEN=pick-a-password \
AI_BASE_URL=https://openrouter.ai/api/v1 AI_API_KEY=YOUR-KEY \
AI_MODEL=nvidia/nemotron-3-super-120b-a12b:free npm start
```

PowerShell:

```powershell
$env:WS_HOST="0.0.0.0"; $env:BRIDGE_TOKEN="pick-a-password"
$env:AI_BASE_URL="https://openrouter.ai/api/v1"; $env:AI_API_KEY="YOUR-KEY"
$env:AI_MODEL="nvidia/nemotron-3-super-120b-a12b:free"; npm start
```

Windows will ask to allow Node.js through the firewall the first time. Allow it on **Private** networks. Port is 8000 unless you set `WS_PORT`.

Find the PC's address with `ipconfig` (the IPv4 address, like `192.168.1.20`). Giving the PC a fixed address in your router saves you from it changing.

### 5. Connect from the iPad

Join the world (you should see *Cubewright add-on ready*), then in chat:

```
/connect 192.168.1.20:8000/pick-a-password
```

You should see *Cubewright connected*. Then try `!ai build a small stone tower`.

## If you don't want the PC on

Run the bridge on a cheap always-on Linux VM instead (`deploy/install.sh` sets it up as a sandboxed systemd service, see the README). Don't open the port to the internet. Put the iPad and the VM on the same VPN (WireGuard has an iOS app; Tailscale works too), set `WS_HOST` to the VM's VPN address, and `/connect` to that address.

## Troubleshooting

| Problem | Try |
|---|---|
| `/connect` says it can't connect | Same Wi-Fi? Bridge running? Firewall allowed on Private? Address and password right? |
| Unknown command `/connect` | Cheats on, and you are an operator in that world |
| Connects, then drops right away | Check the *Require Encrypted WebSockets* setting; run the bridge with `DEBUG=1` to see raw traffic |
| No *Cubewright add-on ready* | Behavior pack not active on this world |
| Dropped after switching apps | Expected on iOS. Type `/connect` again |
