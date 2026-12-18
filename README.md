<p align="center">
  <a href="https://aezroix.com/desktop">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/aez-banner-dark.png">
      <img src=".github/assets/aez-banner-light.png" alt="AEZ for Mac: your Mac, with a guide who asks first." width="840">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://github.com/one7L/aez-releases/releases/latest"><b>Download for Mac</b></a> ·
  <a href="https://aezroix.com/desktop">Website</a> ·
  <a href="https://aezroix.com/desktop/how-to">How to set it up</a> ·
  <a href="https://aezroix.com">AEZROIX</a>
</p>

<p align="center">
  <img alt="macOS 14 or later" src="https://img.shields.io/badge/macOS-14%2B-000000?style=flat-square&logo=apple&logoColor=white">
  <img alt="Apple silicon" src="https://img.shields.io/badge/Apple%20silicon-arm64-000000?style=flat-square">
  <img alt="Signed and notarized" src="https://img.shields.io/badge/signed-notarized-EBB740?style=flat-square&labelColor=000000">
  <img alt="Free" src="https://img.shields.io/badge/price-free-000000?style=flat-square">
</p>

# AEZ for Mac

Say what you need, out loud or typed. AEZ works in your apps, shows you what it's doing, and stops to ask before anything that sends, buys, pays, deletes or submits.

This repository holds the official, signed and notarized downloads of AEZ for Mac. It contains no source code.

## Quick start

1. **Download** `AEZ.dmg` from the [latest release](https://github.com/one7L/aez-releases/releases/latest).
2. **Open it** and drag **AEZ** into **Applications**.
3. **Open AEZ.** Setup walks you through it:
   - **Pick your agent:** an account already on your Mac, a model that runs on your Mac (free, best for short tasks), or your own key.
   - **What is sent, and to whom:** shown in plain words. Nothing leaves your Mac until you agree.
   - **Let AEZ see, hear and act:** Screen Recording, Accessibility, and Microphone if you want to talk to it.
   - **Talk to it:** hold Control and Space.
   - **Try it safely:** a short practice run in a pretend app.

Press **Esc twice** at any time to stop AEZ. Full guide: [aezroix.com/desktop/how-to](https://aezroix.com/desktop/how-to).

### Requirements
- A Mac with Apple silicon
- macOS 14 or later
- About 330 MB of free space, plus room for a local model if you choose one (a few GB)

## Asks first
Before anything you can't take back (send, buy, pay, delete, submit, sign in), AEZ stops and asks you. The question can't be switched off in AEZ, and a connected agent can't answer it for you.

## Connect Claude Code
The connector is off until you turn it on, and it only works on your own Mac.

1. In AEZ, open **Settings › Safety** and turn on **Let an agent on this Mac control AEZ**.
2. In Terminal:
   ```sh
   claude mcp add aez -- /Applications/AEZ.app/Contents/Resources/brain/python/bin/python3 -I -B -m freefall.cli mcp
   ```
3. Ask Claude Code something like: *"Use AEZ to open Notes and start a list called Groceries."*

While an agent is in control, AEZ says "An agent is driving". Anything risky still asks **you**, in AEZ.

## Check your download
Every release lists the SHA-256 of `AEZ.dmg` in `SHA256SUMS`:
```sh
shasum -a 256 ~/Downloads/AEZ.dmg
```
The app is signed with Developer ID and notarized by Apple. To confirm:
```sh
spctl -a -vv /Applications/AEZ.app
```

## Privacy, in plain words
- You choose the model. With one on your Mac, your screen goes only to that model. With a cloud model, that provider sees what you share with it, and AEZ tells you so before the first task.
- Your key is kept in your Mac's Keychain and only goes to the provider you picked. Never to us.
- No AEZ account is needed.

## Windows
A fuller version for Windows is coming soon.

## Help and feedback
- Something broken? [Open an issue](https://github.com/one7L/aez-releases/issues/new/choose).
- Security problem? See [SECURITY.md](SECURITY.md). Please don't post it publicly.

---

Made by [Harmony AI Technologies](https://harmonyaitechnologies.com), the team behind [AEZROIX](https://aezroix.com). AEZ is built on open-source work; every project is credited in the app's About window.

AEZ, AEZROIX, AEZ's face, the AEZROIX rosette and the AEZ and AEZROIX wordmarks are trademarks of Harmony AI Technologies. Only downloads from this repository and aezroix.com are ours.
