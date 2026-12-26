---
name: accio-kling-ecommerce-visuals
description: |
  Generate studio product photography, lifestyle lookbooks, virtual try-on visuals,
  and short promotional product videos for cross-border ecommerce listings using
  Kling AI's Official Remote MCP server (OAuth 2.1, zero API key management).
  Works with Global (https://kling.ai/mcp/plugin) and China Mainland
  (https://klingai.com/mcp/plugin) Kling accounts.

  Use cases:
  - Create main Amazon / Shopify / TikTok Shop hero & lifestyle images from a brief or product shot
  - Generate consistent multi-angle product visuals and Elements using Kling Image 4.0 & Omni-Ref
  - Produce 480p fast storyboard drafts and upgrade winning clips to 1080p ads via draft_to_final_video
  - Add multilingual voiceover, lip-sync, or background music with Kling Audio 1.0
metadata:
  openclaw:
    author: klingai-developer
    homepage: https://kling.ai/app/mcp/guide
    emoji: "🎬"
---

# Accio × Kling Ecommerce Visuals & Product Video

Turn sourced product briefs and supplier photos into conversion-ready ecommerce images, UGC/try-on clips, and 1080p promotional videos using **Kling AI's Official Hosted Remote MCP** server—with standard OAuth 2.1 sign-in (PKCE + Dynamic Client Registration) so sellers use their own Kling account credits without managing static API keys.

Built to complement [Accio Agent Skills](https://github.com/AccioWork/agent-skills) sourcing, tariff, and listing workflows.

## Quick Demo

> **User:** Create a lifestyle product photo and a 5-second TikTok ad clip for our stainless steel insulated travel mug.

> **Agent:**
> 1. Checks live models & account balance via `who_am_i` and `query_membership_and_credits`.
> 2. Generates a clean lifestyle keyframe via `text_to_image` (`kling-image-o1` / Image 4.0 style lighting).
> 3. Submits a fast 480p `kling-video-v4_5_preview` `image_to_video` draft anchored to the lifestyle shot.
> 4. Polls `query_tasks`, lets the seller preview the draft, and upgrades the winner to 1080p via `draft_to_final_video`.

## Capabilities

| Capability | MCP Tool(s) | Typical Ecommerce Use |
|------------|-------------|-----------------------|
| **Live Capability Discovery** | `who_am_i`, `query_membership_and_credits` | Discover supported models, parameter defaults, and verify account credits before paid jobs |
| **Product & Lifestyle Stills** | `text_to_image`, `image_to_image`, `file_upload` | Main listing hero images, studio cutouts, seasonal scenes, multi-angle product variants |
| **Consistent Brand Elements** | `element_create`, `element_list`, `omni_ref_video` | Keep the exact product SKU, packaging, or model appearance consistent across shots |
| **480p Draft → 1080p Promo Video** | `text_to_video`, `image_to_video`, `draft_to_final_video` | Rapid 480p concept validation with `kling-video-v4_5_preview`, then 1080p final ad export with synced audio |
| **Motion Transfer & Async Polling** | `motion_library_list`, `motion_control`, `query_tasks` | Apply camera/presenter motion presets and retrieve completed image/video URLs |

## How It Works

Connect your MCP-compatible agent (`Accio Work`, `Claude Code`, `Cursor`, `OpenClaw`) to Kling AI's official Streamable HTTP Remote MCP endpoint:

- **Global:** `https://kling.ai/mcp/plugin` ([Setup Guide](https://kling.ai/app/mcp/guide))
- **China Mainland:** `https://klingai.com/mcp/plugin` ([Setup Guide](https://klingai.com/app/mcp/guide))

Authentication uses **OAuth 2.1 with Dynamic Client Registration (DCR) and PKCE S256**—no static API key environment variables required.

### Example Client Config

```json
{
  "mcpServers": {
    "kling-ai": {
      "url": "https://kling.ai/mcp/plugin"
    }
  }
}
```

## Agent Instructions

1. **Discover & verify first:** Call `who_am_i` and `query_membership_and_credits` before submitting generation tasks so model IDs, allowed durations/resolutions, and available credits match the user's live account.
2. **Upload or reuse local product assets:** If the seller provides a local product image, call `file_upload` to obtain an upload ticket/URL first, or register a reusable SKU via `element_create`.
3. **Iterate affordably:** For video ads with `kling-video-v4_5_preview`, generate a `480p` draft (`text_to_video` or `image_to_video`) first; only invoke `draft_to_final_video` for `1080p` once the seller approves the motion and framing.
4. **Poll until settled:** Call `query_tasks` with the returned `generationId` until status reaches `COMPLETED` or `FAILED`, and return the output asset URLs cleanly (note: generated CDN URLs expire after 24 hours—remind the user to download final assets).

## Error Handling

- **`401 Unauthorized` / token expired:** Re-run the client's OAuth 2.1 login flow against `https://kling.ai/mcp/plugin` (Global) or `https://klingai.com/mcp/plugin` (China Mainland; regional credits are separate).
- **Insufficient credits:** Report current credits from `query_membership_and_credits` without retrying paid generation calls.
- **Invalid model or parameter:** Re-read supported schema values directly from `who_am_i` before retrying.

## Related Accio Skills

- [**Import Tariff & HS Code Calculator**](../accio-import-tariff-hs-code-calculator/SKILL.md) — Calculate duties and landed costs before launching ad creatives for a SKU
