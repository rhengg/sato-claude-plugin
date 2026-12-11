---
name: delete-video
description: Safely delete one or more Sato Player videos, checking first which players use them. Use when the user asks to delete, remove or get rid of a Sato video or free up storage by removing specific videos.
---

# Delete a Sato video

Deleting a video is **permanent**. Its files are removed, and anything that plays it, whether a Sato player or a direct link, stops working. Follow these steps in order.

## 1. Identify the exact video

- Search with `list_videos` using `query`. If nothing matches, show the closest names. If several match, list them with name, ID, size and created date, and ask which one.
- Call `get_video` to get its `playback_url`, `hls_url` and `transcoded_urls`.

## 2. Check where it's used

- Call `list_players`, then `get_player` for each player.
- A player uses the video if any source's video address equals the video's `playback_url`, `hls_url` or one of its `transcoded_urls`.
- Report every player that uses it. Say whether it's that player's **only** source, because that player will then play nothing.
- The video may also be linked directly from outside Sato, which you can't check. Mention it.

## 3. Confirm

Ask for explicit confirmation that names the video, its size and the affected players, for example: *"Delete **Launch video** (`<id>`, 240 MB)? The **Hero banner** player uses it and will have no video. This can't be undone."*

Offer to remove or replace the source in the affected players first, using the `player-sources` skill. For several videos, list them all in one confirmation.

## 4. Delete

- Call `delete_video` one video at a time. If one fails, stop and report what was and wasn't deleted.
- If the user agreed, clean up the now-broken sources with `remove_player_source`, or point them to a replacement with `update_player_source`.
- Call `get_usage` to show the storage freed.

## Errors

- `insufficient_scope`: the connection is read-only. The user needs to reconnect Sato and grant write access.
- A subscription error: video tools need an active plan. Point the user to the Sato dashboard.
