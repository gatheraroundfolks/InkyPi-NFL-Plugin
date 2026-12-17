
## Fork notes

This is a fork of [shadal18/inkypi-nfl-team-schedule](https://github.com/shadal18/inkypi-nfl-team-schedule) (MIT, see LICENSE).

Changes:
- Standings now use `https://site.api.espn.com/apis/v2/sports/football/nfl/standings`; the old `/apis/site/v2/.../standings` URL returns 404, which made the plugin show "No Upcoming Games" even when games exist.
- A standings failure no longer hides the schedule; the game is shown without team records and the error is logged.
