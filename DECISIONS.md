# DECISIONS — superseded decisions and why

## 2026-12-03 · The club edits its site in a Google Sheet (superseded)

- **Was (2026-11-21 to 2026-11-22):** the site read fixtures, news, lotto, the Sponsors
  Directory, club settings (Club tab) and page text (Pages tab) from one published Google
  Sheet, "Blessington GAA website" in Patrick's Drive. `CLUB.sheet` held its "Entire
  document" publish link; the site read each tab's gid from the `pubhtml` page and fetched
  it as CSV. `sheet-template/setup.gs` built the Sheet with checks, a "How to" tab and two
  phone forms ("Post news", "Add a result"). A failed tab showed a "check Facebook" message.
- **Now:** the club emails Bixbo once a month with changes, or uses the Bixbo portal.
  The Sheet's data was copied into `CLUB` with a date (`CLUB.fixtures`, `CLUB.news`,
  `CLUB.lotto.asOf`), and the Sheet code, `SHEET-SETUP.md` and `sheet-template/` were
  removed.
- **Why:** a business decision for every Bixbo client (Patrick, 2026-12-03). The Sheet
  looked cheap next to the portal. It was a second system to build and watch, a club could
  break it, and a club Sheet usually belongs to one volunteer's Google account and is lost
  when they leave. See `Desktop\Bixbo-Clients\DECISIONS.md`.
