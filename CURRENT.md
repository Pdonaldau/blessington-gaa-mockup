# CURRENT — Blessington GAA mockup

Updated 2026-12-03 (Google Sheet removed). Live site last checked against this file: 2026-11-26.

## Goal now

Win the Blessington GAA committee's approval for a website rebuild.
The PRO has seen the concept and liked it. The committee sees it next.

- Repo: `Pdonaldau/blessington-gaa-mockup`, GitHub Pages from `main`, root folder.
- Live: https://pdonaldau.github.io/blessington-gaa-mockup/
- It replaces https://blessingtongaa.ie, which is on Squarespace.

**A push to `main` publishes at once. There is no staging.**

**The repo must stay public.** GitHub Free serves no Pages site from a private repo.
On 2026-11-24 the repo was made private: the site went to 404 and the Pages settings
were wiped. Making it public again did not bring the site back. Pages had to be
switched on again (`main`, root) on 2026-11-25. The other mockups are on Cloudflare
Workers, so their repos can stay private.

## State

The six tasks in the 2026-11-13 to-do list are done and pushed.
The hero now has archive footage of club players as a fixed backdrop. Patrick confirmed it plays on his PC and his phone.
A sponsors directory panel (`#page-directory`, titled "Sponsors Directory" since 2026-11-22) was added on 2026-11-18. The PRO sent the Listry GAA directory (a WordPress plugin page by Pallas Marketing) as an example of what the club wants.
**No Google Sheet (2026-12-03).** The club changes content in two ways only: an email to
Bixbo once a month, or the Bixbo portal. The Sheet code, `SHEET-SETUP.md` and
`sheet-template/` are removed. The Sheet's data now lives in `CLUB` as dated copies:
`CLUB.fixtures` (50 games, copied 22 Nov 2026), `CLUB.news`, and the lotto in
`CLUB.lotto.sample` with `asOf: '27 Oct 2026'`. Club settings and page text were already
in `CLUB`. The page labels these copies with their date. History: `DECISIONS.md`.

**Bixbo portal test (2026-11-26).** The site also reads `CLUB.portal`
(`https://bixbo.com/content/blessington-gaa/content.json`), published from bixbo.com/admin.
Portal site `blessington-gaa` (schema in `Bixbo-Website\portal\schemas\blessington-gaa.json`):
notice banner, news, lotto, sponsors. A filled portal section wins over `CLUB`; an empty
one, or a portal that can't be reached, leaves `CLUB` in charge. The notice
banner exists only in the portal (`#notice`, top of the header). Shared test account
`admin@gaa.ie`, customer role, this site only, fixed password with no forced change (Patrick
has it; never write it in this public repo). After testing: `user reset admin@gaa.ie` or
`user disable admin@gaa.ie` on the server.

## Next step

Where the dated copies came from (2026-11-22, public sources, via the old Sheet):
- Fixtures: 50 Blessington games, 10 Aug to 27 Nov 2026, copied once from the Wicklow GAA
  team page (officialwicklowgaa.ie/fixtures-results/team/blessington/be6c7b09-4f88-532b-6c6b-35bbcd522248/).
  Home or Away is by venue (Home only at Blessington). The conceded U14 game is left out.
  The club's fixtures are kept by Graham Keogh (club web admin); Patrick won't contact him
  before the committee decides.
- Lotto: the 27 Oct 2026 draw. News: the 20 Nov 2026 Senior Ladies management post.
- Directory: `CLUB.directory.listings` is empty, so labelled samples show. Each real listing
  needs the business's agreement.
- The old Sheet "Blessington GAA website" is still in Patrick's Drive. The site no longer
  reads it.

In order:

1. **Keep fixtures fresh until the committee meets**: recopy into `CLUB.fixtures` from the
   Wicklow GAA page by hand when needed, and update `CLUB.fixturesAsOf`. Don't scrape it
   automatically (fragile, no permission).
2. **After a yes: automatic fixtures** from the Foireann Open Data API (see the template's
   `BACKLOG.md`). The club must request the API key.
3. **Before the committee** (Patrick, with the PRO): "Facts to confirm" in `LAUNCH.md`;
   lotto draw day, time and rhythm (`CLUB.lotto`); sponsor differences in `SPONSORS-CHECK.md`;
   Children's Officer contact and current committee; directory fee, tiers and first businesses.
4. **After a yes**: the migration runbook (`Desktop\Bixbo-Clients\migration\RUNBOOK.md`; `LAUNCH.md` is superseded), then port the editing upgrades to the template, then a
   Bixbo client tracker (see the template's `BACKLOG.md` for the onboarding and CRM decisions).

Stop condition: the committee says yes or no. On yes, work through the migration runbook.
Either way, then move this folder to `Desktop\Bixbo-Clients\blessington-gaa\` and the
template to `Bixbo-Clients\_template\`, copying the Claude Code memory folder across
(steps in `Desktop\Bixbo-Clients\README.md`). Annacurra's approach waits for this decision.

## Rules that must hold

- Static site, one `index.html`, no build step.
- Club settings stay in the `CLUB` object at the top of the script, so the site can be reused for another club.
- The `noindex, nofollow` robots tag stays until the club approves launch.
- All portal text is escaped with `esc()` before it reaches the page. Portal and `CLUB` links pass through `safeLink()`.
- Never build, offer or mention a Google Sheet. Changes come by email or the portal.
- A dated copy (fixtures, news, lotto) always shows its date on the page.
- Never invent club facts. A gap is shown as "Content to come from the club" (a `todo:` entry in `CLUB.pages`).
- Sample data is always labelled "sample" on the page.
- The hero footage (`media/hero-reel-v2.mp4`) is the fixed background of the whole page. Sections use one see-through blue tint, `rgba(15,32,72,.6)`, so the footage shows between blocks. Cards, panels and strips are solid. Rules are in the FOOTAGE BACKDROP block at the end of the styles. A new section uses the same tint, and a new card needs a solid background.
- Encode any new reel as H.264 Main profile, `yuv420p`. The first encode came out as 4:4:4, and desktop Chrome and Edge showed only the poster frame. Give a re-encoded reel a new file name, so browsers can't reuse a cached copy.
- Put no blend modes, filters or transforms on the hero `<video>`. Those stopped the video painting on a desktop PC. The greyscale is baked into the file. The raw clips in `vid_assets/` are git-ignored.

## Decisions in force

- **A row with a score is a result.** Fixtures and results are one list (`CLUB.fixtures`); nobody moves a row.
- **Fixtures filter by code, then by age** (2026-11-22). The `group` field is the code: Football, Ladies Football, Hurling or Camogie. Buttons show for the codes in `CLUB.codes` (Blessington: football, ladies, hurling; no camogie found on the club site), plus any code that has games in `CLUB.fixtures`. A second row filters All ages, Adult or Juvenile. Juvenile is read from `group` and `team`: U18 or younger, Minor, Academy, boys, girls. U19 and older count as adult. Old `group` values (Men, Ladies, Juvenile, Hurling) still work. Each list shows 5 games, then "Show all N". Ported to the template on 2026-11-22 as `CLUB.fixtureCodes` (template `aef1f25`).
- **Club pages are in-page panels, not separate HTML files.** Any link to `#page-<key>` opens the panel built from `CLUB.pages.<key>`.
- **Each code has its own page** (2026-11-22). Ladies Football (`#page-ladies`) sits next to Hurling; "Adult men & ladies" became "Men’s Football" (matching names for matching codes). Boys' and girls' team managers stay on the Juvenile page only, so each fact is in one place.
- **No "next" date is typed.** Next match is the earliest upcoming fixture. Next lotto draw comes from `CLUB.lotto.firstDraw` plus `everyDays` (14). The portal's lotto section can override it.
- **Sample fixtures are dated relative to today**, so the demo never goes stale.
- **"Right now" shows the two newest news posts** (portal, else `CLUB.news`). `CLUB.pinned` cards fill any gap.
- **The Sponsors Directory is a panel, fed from `CLUB.directory.listings`.** While it is empty, the labelled sample listings show, so the panel is never empty. Not a WordPress directory like the Listry example. Fields: name, tag (category), tier, text, phone, email, website, address, logo, facebook, instagram. Cards are compact rows (logo, name, tier, category); a tap opens the description and Call/Website/Map buttons in place. Main sponsors come first, with a gold border. Sample listings are made-up businesses named "Sample …" with the dead number 01 000 0000, never real local businesses. Sponsor names in the marquee link to the panel.
- **Site Sponsor bar** (ported from the template, 2026-12-03). A slim bar above the menu that stays at the top on scroll, plus a footer line, both from `CLUB.siteSponsor`. It holds a placeholder, "Example Sponsor" (labelled "sample", links to example.com), until the club names a real one. Set it to `null` to remove both.
- **Sponsor logos are copies in `media/sponsors/`, not links to Squarespace.** They were copied from blessingtongaa.ie on 2026-11-18, so they keep working after the old site closes. They scroll in a slim strip under the news ticker that opens the directory. On phones the "Our sponsors" label hangs below the strip as a tab, so the logos get the full width. `CLUB.sponsors` entries are `[name, logo file, 1 for a white tile]`.
- **A reusable template lives at `C:\Users\pdona\Desktop\gaa-club-template`**, copied from this repo at `8123d1e` on 2026-11-19, for pitching to other clubs. It has its own git repo, on GitHub at `Pdonaldau/gaa-club-template`. When this site changes, decide whether the change belongs in the template too.
- **The Welfare panel names no Children's Officer.** The current site names two different people. Only the role email is shown.

## How to test

There are no automated tests. Serve the folder and open it in a browser:

```powershell
py -3 -m http.server 8765 --bind 127.0.0.1
```

Check two states: portal reachable and portal unreachable (block `bixbo.com` in devtools).
The page must show no console errors, and every `#page-<key>` panel must open.
