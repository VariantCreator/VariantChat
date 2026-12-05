# Changelog

## 1.0.8

* Updated for Valheim 1.0.32.

## 1.0.7

- Fixed mention detection and added player suggestions when typing @.
- Drafts now stay with each channel and DM.
- Added separate DM and mention sounds, with 15-minute and one-hour pauses.
- Added a personal text size slider and search for recent session chat.

## 1.0.6

- Added a notification volume slider and sound preview.
- Server admins can sync volume for everyone or let players choose their own level. Sound On/Off stays personal.

## 1.0.5

- Added Roles beside Style so players can choose their own public badge.
- Admins can set each role to Public or Hidden. Roles start hidden until an admin makes them public.
- Player choices save on the server. Hidden roles stay available for admin assignment.

## 1.0.4

- Added a green Viking badge and up to eight custom display roles with their own names and colors.
- Server admins can create roles and assign them through the chat window. Badges grant no permissions.
- Added a scrollable role selector. Existing staff badges and saved assignments carry over.

## 1.0.3

- Admins can assign or remove one player's badge in game. Changes save on the server and show for everyone.
- Added badge labels, colors and a role-status page for admins. Badges also show in the DM player picker.
- Click player names to DM, mention or mute them.
- Added mention highlights, unread DM alerts and optional sounds.
- Auto-scroll pauses while reading older messages. Use Jump to latest to catch up.
- Fixed emoji clicks selecting the whole message. You can add several emojis in a row.
- Fixed badge sync after slow connections and added clearer status messages in the log.

## 1.0.2

- Added Owner, Admin and Moderator badges for chat and DMs.
- Added server SteamID64 lists that reload when saved. Badges do not grant permissions.
- Moved settings into `BepInEx/config/Variant Chat/` and kept existing values.

## 1.0.1

- Fixed the false "DM unavailable until you join a world" notice after sending a DM.
- New messages automatically scroll into view.
- DM messages show the sender's name without "to/from" labels or arrows.

## 1.0.0

Initial release.

- Valheim-style chat window with clickable channels, emojis and private messages.
- Optional Groups, Guilds and BetterChat integration.
- Personal background opacity, defaulting to 50%.
- Server-admin controls for shared size, title and channel colors, hidden from regular players.
