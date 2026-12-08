---
name: library-cleanup
description: Audit and tidy a Sato Player account by finding videos not used in any player, empty or duplicate players, and the largest files using storage. Use when the user wants to free up storage, clean up old or test content, or get an overview of their Sato library.
---

# Clean up a Sato library

## 1. Collect (read-only)

- Page through `list_videos` with `limit: 200` and increasing `offset` until you have `total` items.
- Do the same with `list_players`.
- Call `get_player` for each player to get its sources. For large accounts, tell the user this may take a while.
- Call `get_usage` for storage used against the plan limit.

## 2. Analyse

- **Unused videos:** videos whose `playback_url`, `hls_url` and `transcoded_urls` don't appear in any player's sources.
- **Empty players:** players with no sources.
- **Likely duplicates:** videos with the same name and size, or players with the same name.
- **Biggest files:** the top videos by `size_mb`, plus how much storage removing the unused ones would free.
- **Test content:** names containing words like "test", "copy", "untitled" or "old".

## 3. Report, then ask

Show a table for each group, with name, ID, size and created date, and the total storage that could be freed. **Don't delete anything yet.**

## 4. Delete only what the user picks

- Get explicit confirmation listing the exact items, for example "Delete these 4 videos: …?". Then call `delete_video` or `delete_player` one item at a time.
- Deleting is permanent:
  - Deleting a video breaks any external page that links to its URL directly.
  - Deleting a player breaks every embed that uses it. Warn about this even for players that look unused, because they may be embedded on a website.
- Afterwards, call `get_usage` again and report the new storage figure.

Note: an unused video may still be linked directly from outside Sato. Say so when you recommend deleting it.
