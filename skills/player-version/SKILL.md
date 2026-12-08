---
name: player-version
description: Pin a Sato Player video player to a specific player script version, or reset it to the latest version. Use when the user wants to lock, pin, roll back, upgrade or check the version of a Sato player.
---

# Pin or reset a player's version

By default, a player runs the latest Sato player script. Pinning freezes it at one version. This is useful for avoiding changes on a live page, or for rolling back after an update caused a problem.

## Check the current version

Call `get_player` (or `list_players`) and read `version`. If it's empty, the player follows the latest version.

## Pin

1. Ask for the exact version, for example `1.1.43`. You can't list available versions, so don't invent one. If the user doesn't know, point them to the player settings in the Sato dashboard at https://app.satoplayer.com.
2. Call `set_player_version` with `player_id` and `version`.
3. Confirm with `get_player`.

## Reset to latest

Call `set_player_version` with `version: ""` (an empty string). Mention that the player will now pick up future updates automatically.

## Notes

- A version change takes effect on every page that embeds the player. Confirm the user means this player, especially when names are similar.
- A pinned player misses later fixes and features. If the user is troubleshooting, resetting to latest is often the first thing to try, but ask before you do it.
- For several players at once, list them and confirm before changing them.
