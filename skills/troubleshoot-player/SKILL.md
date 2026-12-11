---
name: troubleshoot-player
description: Diagnose a Sato Player that will not play, shows a black screen, has missing captions, low quality, or an embed that stopped working. Use when the user reports a problem with a Sato player or video.
---

# Troubleshoot a Sato player

Work through the checks in order and stop at the first cause you find. These checks only read data. Ask before you change anything.

1. **Subscription:** call `get_subscription`. If the status isn't active, players and video tools stop working. The fix is to renew in the Sato dashboard.
2. **Usage limits:** call `get_usage`. Bandwidth or storage at or over 100% of the limit can stop playback or uploads.
3. **Player exists:** find it with `list_players`. If it's missing, it may have been deleted, and embeds using its ID will no longer work. Offer to create a new player and give the user the new embed code.
4. **Sources:** call `get_player`.
   - No sources means nothing to play. Add one (see the `publish-video` skill).
   - For each source, check that `media_type` matches the address:
     - HLS playlist (m3u8) → `application/x-mpegURL`
     - MP4 file → `video/mp4`
     - WebM file → `video/webm`
     - A mismatch often causes a black screen. Fix it with `update_player_source`.
   - If a source address belongs to a Sato video, match it against `list_videos` and check that the video still exists. A deleted video leaves a broken source.
5. **Processing:** call `get_video`.
   - If the source uses `hls_url` but transcoding hasn't finished, switch to `playback_url` until it has.
   - Missing captions: check `transcript_url` and the source's `transcripts` (see the `captions` skill).
6. **Settings:**
   - Autoplay that doesn't start usually needs `muted: true` inside `playersettings`.
   - Missing controls usually mean a `playercontrol` key was turned off.
   - A pinned `version` from `set_player_version` can cause odd behaviour. Ask before resetting it to the latest with an empty string.
7. **Embed code:** compare the user's embed with `get_player_embed_code`. A wrong player ID or a missing `allow="autoplay; fullscreen"` is common.

Report what you checked, the likely cause, and the exact fix. Then offer to apply the fix.
