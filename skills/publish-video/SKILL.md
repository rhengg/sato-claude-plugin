---
name: publish-video
description: Upload a new video to Sato Player and turn it into an embeddable player. Use when the user wants to upload, publish, host or embed a video file with Sato, or put an existing Sato video into a player.
---

# Publish a video with Sato Player

You cannot upload file bytes yourself. The user uploads the file, and you handle every other step with the `sato` MCP tools.

## Steps

1. **New file?** Call `create_video_upload_url` with the file name. Give the user the `upload_url` and `form_fields` from the result, and tell them how to upload it. A multipart POST works, for example:
   ```bash
   curl -X POST "<upload_url>" -F "<field>=<value>" ... -F "file=@<path>"
   ```
   Put every entry of `form_fields` before `file`. Then wait for the user to say the upload is done.
2. Call `confirm_video_upload` with the `key` from step 1. Ask the user whether they want adaptive streaming (`transcode`) and captions (`use_caption`). Both depend on their plan.
3. **Existing video?** Find it with `list_videos` (use `query` to search by name), then call `get_video`.
4. Pick the player:
   - New: `create_player` with a name, plus an optional partial config (see the `player-styling` skill).
   - Existing: `list_players`, then pick one.
5. Call `add_player_source` with the video URL:
   - Use `hls_url` with `media_type: application/x-mpegURL` when the video has been transcoded.
   - Otherwise use `playback_url` with the file's MIME type, such as `video/mp4`.
6. Call `get_player_embed_code` and show the user the `iframe_html` snippet and the `embed_url`.

## Notes

- Transcoding and captions run in the background. Check `get_video` for their status. You can add the source with `playback_url` right away and swap in `hls_url` later with `update_player_source`.
- Video and player tools need an active Sato subscription. If a tool reports there isn't one, point the user to https://app.satoplayer.com.
- If a write tool fails with `insufficient_scope`, the connection is read-only. The user needs to reconnect and grant write access.
