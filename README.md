# KS Client

A small launcher for Minecraft: Java Edition on Windows 10. It is an early test build.

**Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.**

## What it does

- Signs you in with your own Microsoft account and checks that you have a Minecraft: Java Edition profile
- Downloads the official game files and Java runtime from Mojang's servers
- Lets you pick a release version and play
- Offers extra offline profiles for singleplayer and offline-mode servers. They work only after a Microsoft account that owns the game has signed in on the same PC.

## Sign-in and privacy

- You sign in on Microsoft's own page in your web browser, so KS Client never sees your password.
- Your sign-in token is stored on your PC, in `%USERPROFILE%\.ksclient`.
- KS Client does not modify or redistribute game files.

## Built with

Go and the Windows API.
