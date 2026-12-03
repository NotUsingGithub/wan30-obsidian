# Wan30 Video (`wan-thirty-video-generator`)

Obsidian plugin for a [wan30.video](https://wan30.video/) account. It speaks the same Streamable HTTP MCP endpoint as the Wan30 command line client: `POST {origin}/api/mcp/`.

Purchased wan30.video credits are required for generation. Sign-up, check-in, and gift credits alone do not qualify. Estimate does not create a video. Generation stays off until you turn on **Spend purchased credits** for the quote you just saw. That confirmation is local and is not sent. The request contains `input` and `requestId` only.

This is not an official Alibaba, DashScope, or Tongyi client. There is no image-generation tool. The plugin does not read `.env` files or a credential store, and it does not follow redirects.

Authors: Wan30 and NotUsingGithub. MIT license.

## Commands

- **Show account status** calls `account_status`.
- **List models** calls `list_models`.
- **Show model input** calls `get_model` for `wan30-text-to-video`, `wan30-image-to-video`, or `wan30-reference-to-video`.
- **Estimate video** calls `estimate_generation` and stops.
- **Generate video into this note** estimates first, then waits for the spend toggle. Only the toggled action calls `generate_video`. It then polls `get_task` until `SAVED_TO_R2`, `COMPLETED`, or `FAILED`. A wait timeout does not cancel the task.
- **Show recent tasks** calls `list_tasks` with limit 20.
- **Read a task** calls `get_task`.
- **Insert MCP configuration** inserts the local stdio config for `@wan30/cli`. It does not contain an access token.

Optional fields that you leave blank are not sent. Image and reference models take HTTPS URLs you already have. There is no upload command.

The CLI behind the inserted config needs Node.js 22 or newer, on macOS or Linux, including WSL. Native Windows is not supported.

## Setup

1. Sign in with the [Wan30 CLI](https://wan30.video/cli/) and copy the access token yourself.
2. In Obsidian, open **Settings → Wan30 Video** and paste the token. Set the service origin only if it is an exact HTTPS origin. The default is `https://wan30.video`.

Network calls use Obsidian `requestUrl` and go only to `{origin}/api/mcp/` or `{origin}/api/mcp/disconnect/`.

## Manual install

This ZIP is a manual install, not a community listing. Unzip it so these files sit together:

`<vault>/.obsidian/plugins/wan-thirty-video-generator/manifest.json`
`<vault>/.obsidian/plugins/wan-thirty-video-generator/main.js`
`<vault>/.obsidian/plugins/wan-thirty-video-generator/styles.css`

Reload Obsidian and enable **Wan30 Video**. Build the ZIP from this repository root with:

```sh
node test/run.mjs
node package.mjs
```

`package.mjs` writes `/opt/cursor/artifacts/wan-thirty-video-generator-0.1.1.zip` and a sibling `.sha256` file. The archive contains only `manifest.json`, `main.js`, and `styles.css`. `package.json` sets `"type": "commonjs"` so the tests can load `main.js`. It is not a release asset.

## Community directory

This repository root is the plugin source. It is not an Obsidian community listing. Official submission reads `README.md`, `LICENSE`, and `manifest.json` from this root, then downloads release assets. This import does not open that listing.

1. The default branch of https://github.com/NotUsingGithub/wan30-obsidian contains `README.md`, `LICENSE`, and `manifest.json`.
2. The GitHub release tag is exactly `0.1.1`, with no `v` prefix, because it must match `manifest.json` `version`.
3. That release attaches `main.js`, `manifest.json`, and `styles.css`. Obsidian downloads those three files. It uses the repository `manifest.json` to find the version.
4. `versions.json` is at this repository root and maps `0.1.0` and `0.1.1` to Obsidian `1.4.0`. Obsidian consults it only when the installed app is older than `minAppVersion`. It is not a substitute for the release.
5. The community directory pull request to `obsidianmd/obsidian-releases` is not opened here. Submit later at [community.obsidian.md](https://community.obsidian.md) with the Obsidian account that owns the plugin, after linking GitHub. The directory checks the `id` `wan-thirty-video-generator` for uniqueness. The id cannot contain `obsidian` and cannot end with `plugin`. The display name cannot contain `Plugin` or `Obsidian`.

Until that directory request is accepted, `wan-thirty-video-generator` will not appear in Obsidian's community browser.

## Links

- [Wan30](https://wan30.video/)
- [MCP](https://wan30.video/mcp/)
- [Usage guide](https://wan30.video/mcp/guide/)
- [CLI](https://wan30.video/cli/)
- [Credit packs](https://wan30.video/pricing/)
- [Source](https://github.com/NotUsingGithub/wan30-obsidian)
