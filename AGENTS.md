# isaac-unlock-planner

Public repo (MIT). Docs and comments are English; Korean is for UI strings only. Layout and data flow are in [README.md](./README.md).

## Deploy

- A push to `main` deploys through Cloudflare Workers Builds. Check the commit's check-run "Workers Builds: isaac-unlock-planner". The dashboard is the owner's job.
- The build variable `PNPM_VERSION=10.30.2` must stay set — without it Cloudflare uses pnpm 10.11.
- Keep manual deploy and wrangler instructions out of the README. Manual deploy is `pnpm run deploy`.

## Decided — don't reopen

- No login and no image proxy. Both were removed ("do we really need all this?"). Sprites hotlink the wiki's `/images/` URLs.
- The worker keeps only `/api/resolve` and `/api/isaac?steamid` (the Steam API needs a key and sends no CORS), both rate-limited per IP.
- UI follows the in-game encyclopedia: grey paper, ink borders, the pixel font in `src/fonts`. No pill tabs, no dashed tags, no explanatory sentences or legends on screen.

## Landmines

- The achievement schema comes back in English even with `l=koreana`. The game has no Korean achievement strings.
- Steam descriptions say little more than "Unlocked a new character." Per-run advice (character × boss) needs the wiki's unlock conditions.
- Call the wiki.gg API with a short bot User-Agent (`isaac-unlock-planner/0.1`). `Special:FilePath` is blocked; `/images/` works.
- Similar tools exist (isaac.pyxol.com, isaac-checklist, save-file tools). Don't claim there are none. This one's angle is per-run advice from the web and Steam alone.
