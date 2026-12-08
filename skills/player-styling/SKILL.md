---
name: player-styling
description: Change how a Sato Player video player looks and behaves, such as colours, controls, autoplay, loop, mute, aspect ratio, thumbnail or branding. Use when the user asks to create, restyle or configure a Sato player.
---

# Style a Sato player

Use `create_player` for a new player, or `update_player` with the `player_id` from `list_players`. Both take a **partial** `config`. Only the keys you send change, and nested objects are deep-merged. Call `get_player` first when you need the current values.

## Mapping requests to config

| User says | Config |
|---|---|
| "autoplay", "start muted", "loop" | `playersettings: { autoplay: true, muted: true, loop: true }` |
| "use it as a background video" | `playersettings: { use_as_BG_video: true, autoplay: true, muted: true, loop: true }` |
| "hide the volume / fullscreen / progress bar" | `playercontrol: { volume: false, full_screen_icon: false, progress_bar: false }` |
| "brand colour #FF5A36" | `playerstyle: { player_brand_color: "#FF5A36" }` |
| "white icons", "rounded corners" | `playerstyle: { icon_color: "#FFFFFF", player_corner_radius: "12px" }` |
| "vertical / square video" | `aspect_ratio: "9:16"` or `"1:1"` (the default is `"16:9"`) |
| "title / description" | `videotitle`, `videodescription` |
| "thumbnail / logo" | `playerThumbnailImageUrl`, `playerBrandingImageUrl` (image URLs), with `playercontrol.thumbnail` / `playercontrol.branding` set to `true` |

Other `playercontrol` keys: `video_frame`, `playpause`, `center_playpause`, `time_stamp`, `video_name`, `settings_menu`, `back_button`, `gradient`, `osd_auto_hide`, `scrubber`.

Example `update_player` call:

```json
{
  "player_id": "<id>",
  "config": {
    "playersettings": { "loop": true },
    "playercontrol": { "volume": false },
    "playerstyle": { "player_brand_color": "#FF5A36" }
  }
}
```

## Notes

- `playerstyle` values are CSS strings, so include units such as `"12px"`.
- `premium` keys (`layoutConfig`, `playerCTA`, `rapidEngage`, `transcoding`, `caption`) only work on plans that include them.
- `set_player_version` pins the player script version. Pass an empty string to return to the latest version. Only change it when the user asks.
- After a change, offer the embed code from `get_player_embed_code` if the player isn't embedded yet. If the aspect ratio changed, existing embeds may need the new iframe size.
