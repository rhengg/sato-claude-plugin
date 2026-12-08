---
name: delete-player
description: Safely delete one or more Sato Player video players, and optionally the videos only they use. Use when the user asks to delete, remove or get rid of a Sato player.
---

# Delete a Sato player

Deleting a player is **permanent**. Every website embed that uses it stops working right away. Follow these steps in order.

## 1. Identify the exact player

- Search with `list_players` using `query` set to the name the user gave.
- **No match:** say so and show the closest names. Never guess.
- **Several matches:** list them with name, ID, created and updated dates, and ask which one to delete.
- Call `get_player` for the chosen player so you can show what it contains.

## 2. Show the impact

Tell the user:

- The player name, ID and `embed_url`.
- Its sources (videos). Deleting the player does **not** delete these videos.
- That any page embedding this player (iframe `src` containing the player ID) will break. You can't see where it's embedded, so ask the user to check their site.

If the user mainly wants the content gone from a page, offer the alternatives below. Both keep the embed working:

- Swap the video with `update_player_source`.
- Remove it with `remove_player_source`.

## 3. Confirm

Ask for explicit confirmation that names the player, for example: *"Delete player **Homepage hero** (`<id>`)? Embeds using it will stop working. This can't be undone."*

Only a clear yes counts. If the user deletes several players at once, list them all in one confirmation.

## 4. Delete

- Call `delete_player` with the `player_id`, one player at a time.
- If the user confirmed several, stop at the first error and report what was and wasn't deleted.
- Afterwards, check with `list_players` that the player is gone.

## 5. Optional: delete its videos too

Only offer this if the user wants to free storage.

1. For each source, find the matching video in `list_videos`. A source matches when its URL is the video's `playback_url`, `hls_url` or one of its `transcoded_urls`.
2. Keep only videos that **no other player** uses. Check with `get_player` on the remaining players, or reuse the `library-cleanup` approach.
3. List those videos with their sizes.
4. Ask for a **separate** confirmation, then call `delete_video` for each one.

## Errors

- `insufficient_scope`: the connection is read-only. The user must reconnect Sato and grant write access.
- A subscription error: player tools need an active plan. Point the user to https://app.satoplayer.com.
