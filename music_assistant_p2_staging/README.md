# Music Assistant Server — P2.0 staging

Short-lived staging add-on for testing Podcasting 2.0 parser work
(funding, guid, location, soundbite, license, publisher, podroll, value,
liveItem) against real feeds before upstreaming the changes.

Base image: `ghcr.io/jgruber/music-assistant-server:p2-funding` — built
from the fork's `p2/funding-deploy` branch. The image advances every push
to that branch; this add-on's config pins the tag, not the sha, so a
rebuild from HA picks up the latest build. See the server fork for what
is actually on that branch.

## Side-by-side with the real fork

This add-on runs on a **different** ingress port (8096) and uses a
**different** slug (`music_assistant_p2_staging`), so it installs
side-by-side with `music_assistant_anon` without replacing it. Its
`/data` directory is separate too — a fresh, empty library.

**But** both add-ons bind the server on the same host port (host_network).
Stop the production add-on before starting this one. The HA Supervisor
add-on page has a boot toggle; set this one to `boot: manual` so it never
auto-starts.

## How to use it

1. Install this add-on from the HA Add-on Store (Repositories →
   `jgruber/music-assistant-server-addon`).
2. Set `boot: manual` immediately.
3. Stop the production `music_assistant_anon` add-on.
4. Start this one. First start is a cold library.
5. Add a Podcasting-2.0 podcast feed through the Music Assistant UI.
6. Verify the parsed metadata via JSON-RPC or the podcast detail panel.
7. When finished: stop this add-on, start the production add-on back up.

## Rollback

Stop and uninstall this add-on; delete `/mnt/data/supervisor/apps/data/*music_assistant_p2_staging*/`
if you want its (separate) data gone too.
