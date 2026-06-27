# Proposal: Optional TwelveLabs Pegasus content-aware assist

> Status: proposal / draft. This document does **not** change any runtime
> behavior. It describes an opt-in integration that belongs in the ComeCut
> editor source (the published bundle in `web/assets/js/` is minified output
> and is not the right place to implement it). Opening this on the
> distribution repo so a maintainer can point me at the source repo / plugin
> SDK where it should land.

## What

An **opt-in** "content-aware assist" that uses [TwelveLabs](https://twelvelabs.io)
**Pegasus** (video understanding) to auto-generate a scene description /
highlight summary for a clip on the timeline. It fits the existing AI-provider
pattern ("100+ Global APIs & Large Models") and the right-click track plugin
menu already used by the ASR / Whisper plugin.

- **Opt-in & non-breaking:** disabled unless the user pastes their own
  TwelveLabs API key into editor settings. With no key configured, behavior is
  unchanged.
- **Bring-your-own-key:** the key is read from editor settings / the plugin's
  config — never hardcoded, never shipped.
- **No new heavy dependency:** Pegasus is a remote HTTP API. JS/TS can use the
  official `twelvelabs-js` SDK or a plain `fetch` against the REST API.

## How it would call Pegasus

Pegasus analyzes a video given a **public URL** or an **uploaded asset id**
(it does not accept a bare internal clip id). For a browser editor, the clean
path is: upload the clip as an asset, then analyze the asset.

Minimal REST sketch (the contract verified below):

```js
// BYO key from editor settings — never hardcoded.
const res = await fetch("https://api.twelvelabs.io/v1.3/analyze", {
  method: "POST",
  headers: { "x-api-key": apiKey, "Content-Type": "application/json" },
  body: JSON.stringify({
    video_url: clipPublicUrl,      // or { asset_id } for an uploaded asset
    model_name: "pegasus1.5",
    prompt: "Describe this scene in one sentence for an editor caption.",
    // analyze window must be >= 4s
  }),
});
const { data } = await res.json(); // -> scene-description text
```

Notes / gotchas worth encoding when this is implemented:

- Pegasus needs the analyzed window to be **>= 4s**.
- Source video must be **360p–2160p** (lower resolutions are rejected).
- Direct asset upload is capped at **200 MB**; public URLs up to **4 GB**.
- The call is async on the API side — poll the task until `status: ready`,
  then read `data`. Surface progress in the track menu like the ASR plugin does.

## Verification (run against the live API on 2026-06-27)

- Key/REST reachability: `GET /v1.3/indexes` -> `401` without a key, `200`
  with a key.
- Pegasus URL analyze on a public 720p sample returned coherent text:
  > "The video begins with a dark screen that brightens to reveal a serene
  > landscape featuring pink clouds, green trees, and a grassy field, then
  > transitions to a close-up of purple flowers with a butterfly."

## Why this repo couldn't host the implementation yet

This repository is the **published distribution** (VitePress docs + a minified
Vue bundle). There is no editor source, `package.json`, or build setup here, and
the plugin SDK / examples live in separate repos
(`juntaosun/comecut-example`, `juntaosun/comecut-qwen3-asr`). Implementing the
provider against minified output would be wrong, so this is filed as a proposal.
Happy to send the real PR wherever the editor source / provider registry lives.

You can grab a free API key at https://twelvelabs.io — there's a generous free tier.
