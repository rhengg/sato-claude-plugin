---
name: embed-player
description: Embed a Sato Player video player into a website or app, such as plain HTML, React, Next, Vue, Svelte, WordPress, Webflow, Shopify or Squarespace, including responsive sizing. Use when the user wants to put a Sato player on a page or add it to their codebase.
---

# Embed a Sato player

1. Find the player with `list_players` and call `get_player_embed_code`. It returns `embed_url`, `iframe_html`, `width` and `height`.
2. Always start from `iframe_html` and `embed_url`. Never build the embed URL yourself.
3. Adapt the snippet to the user's stack. If you are working in their codebase, look at how the project builds components first and match it.

## Responsive embed

Unless the user wants a fixed size, make the player scale with its container. Use the ratio from `width`/`height`, or the player's `aspect_ratio`:

```html
<div style="position:relative;width:100%;aspect-ratio:16/9;">
  <iframe src="EMBED_URL" style="position:absolute;inset:0;width:100%;height:100%;border:0;"
          allow="autoplay; fullscreen; picture-in-picture; encrypted-media" allowfullscreen
          loading="lazy" title="PLAYER NAME"></iframe>
</div>
```

## Per platform

- **React / Next:** write a small `SatoPlayer` component that takes an `embedUrl` prop and an optional `aspectRatio` prop. Use JSX attribute names (`allowFullScreen`, a `style` object). In the Next App Router it can stay a server component, because an iframe needs no client JS.
- **Vue / Svelte:** use the same markup in the template, with `embedUrl` as a prop.
- **WordPress:** use a Custom HTML block and paste the responsive snippet.
- **Webflow:** add an Embed element and paste the snippet. Give the parent element a width.
- **Shopify / Squarespace:** use a Custom Liquid section or a Code block, with the same snippet.

## Notes

- Autoplay only works in browsers when the player is also muted. If the user wants autoplay, set `muted: true` inside `playersettings` too (see the `player-styling` skill).
- Always include a meaningful iframe `title`, for accessibility.
- If the player has no sources, the embed shows nothing. Check `get_player` and add a source first (see the `publish-video` skill).
