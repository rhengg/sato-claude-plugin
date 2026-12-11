# Sato Player plugin for Claude Code

Manage your [Sato Player](https://satoplayer.com) account from Claude Code. You can upload and publish videos, create and restyle video players, get embed codes, and check your plan usage, all by asking in plain language.

## Install

```
/plugin marketplace add rhengg/sato-claude-plugin
/plugin install sato-player@sato
```

Then run `/mcp`, choose **sato**, and pick **Authenticate**. Your browser opens the Sato sign-in and permission page. Sign in with your Sato account and click **Allow**. You never share a password or API key with Claude.

## What's included

- **MCP server `sato`**: connects to Sato's hosted MCP server at `https://api.satoplayer.com/mcp`. It provides tools for videos (list, get, upload URL, confirm upload, captions, transcoding, delete), players (list, get, create, update, sources, version, embed code, delete) and usage (current usage, bandwidth history, subscription).
- **Skills**
  - `browse-library`: search and look up videos and players, and see which players use a video.
  - `player-sources`: add, replace, update or remove the videos in a player.
  - `player-version`: pin a player to a script version or reset it to the latest.
  - `delete-video`: safely delete a video after checking which players use it.
  - `publish-video`: upload a video and turn it into an embeddable player.
  - `player-styling`: turn requests like "brand colour #FF5A36, loop, hide volume" into player settings.
  - `usage-report`: summarise bandwidth, storage and plan limits.
  - `captions`: generate captions or transcripts and turn on adaptive (HLS) streaming.
  - `embed-player`: add a responsive player embed to HTML, React, Next.js, WordPress, Webflow and more.
  - `troubleshoot-player`: step through why a player won't play or an embed broke.
  - `delete-player`: safely delete a player after showing which embeds will break, optionally also deleting videos only it uses.
  - `library-cleanup`: find unused videos, empty or duplicate players and storage hogs, then delete only what you confirm.

## What this plugin sends and runs

- The plugin contains no executable code, hooks or scripts. It holds only configuration and Markdown instructions.
- Claude Code sends requests only to `https://api.satoplayer.com`:
  - The MCP endpoint `/mcp`.
  - The OAuth endpoints `/.well-known/*`, `/oauth/register` and `/oauth/token`, used for sign-in.
- Sign-in uses OAuth 2.1 with PKCE in your browser, through `https://app.satoplayer.com`.
- Every tool acts as the signed-in user, with the same permissions as the Sato dashboard.

## Permissions

| Access | What Claude can do |
|---|---|
| Read | List and view videos, players, embed codes and usage |
| Write | Also create, change and delete videos and players |

Delete and remove tools are marked destructive, so Claude asks you before running them. You can disconnect Claude at any time under **Connected apps** in the Sato dashboard.

## Requirements

- A Sato account. Video and player tools need an active subscription. Usage tools always work.
- Captions and adaptive streaming depend on your plan.

## MCP Registry

The server is also listed in the [Official MCP Registry](https://registry.modelcontextprotocol.io) as `com.satoplayer/sato` ([rhengg/sato-mcp](https://github.com/rhengg/sato-mcp)).

## Support

- Docs: https://www.satoplayer.com/documentation/connecting-sato-player-to-your-ai-assistant
- Contact: https://www.satoplayer.com/contact-us
- Privacy policy: https://satoplayer.com/privacy-policy
- Terms: https://satoplayer.com/terms-of-service

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## License

MIT
