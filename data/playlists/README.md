# Playlist backups

One-time copies of the Spotify playlists in the library, with full track lists.
Each dated folder is one backup:

- `playlists.json`: every playlist, with its tracks in order.
- `csv/`: the same tracks, one file per playlist.

Every track carries its URI, so a playlist can be rebuilt from these files,
except where a limit below says otherwise. No tool reads them, and they do not feed the inventory or the vault.

## 2026-12-30

17 playlists, 2018 tracks.

| Playlist | Own or followed | Tracks | Read from |
|---|---|---|---|
| Exit 1: The Breaks, Hold the Rapper | own | 100 | live, 2026-12-30 |
| Exit 2: Too Many Words, No Rapping | own | 100 | live, 2026-12-30 |
| Exit 3: No Words at All | own | 100 | live, 2026-12-30 |
| Exit 4: The Left Hand Knows | own | 100 | live, 2026-12-30 |
| Exit 4B: The Left Hand, Lately | own | 100 | live, 2026-12-30 |
| Exit 5: Desert to Everywhere | own | 100 | live, 2026-12-30 |
| Good News Rap | own | 22 | live, 2026-12-30 |
| New Names: 2026 Hip-Hop | own | 50 | live, 2026-12-30 |
| billy woods: Starter Pack | own | 16 | harvest, 2026-12-19 |
| Some prog | own | 35 | harvest, 2026-12-19 |
| My Shazam Tracks | own | 295 | harvest, 2026-12-19 |
| Some rock! | own | 27 | harvest, 2026-12-19 |
| : some instrumental hip-hop, some electronica, some industrial, some other.  OK, it's all 'Other'. :) | own | 174 | harvest, 2026-12-19 |
| Aesop Bach | followed | 16 | harvest, 2026-12-19 |
| Complete Tzadik Book of Angels | followed | 330 | harvest, 2026-12-19 |
| Tom Waits Complete | followed | 377 | harvest, 2026-12-19 |
| USA! USA? | followed | 76 | harvest, 2026-12-19 |

Limits:

- Aesop Bach cannot be rebuilt on Spotify. All 16 of its tracks are the
  playlist owner's local files (`spotify:local:` URIs), so this is only a track
  listing.
- Playlists marked "harvest" were read on 2026-12-19. On 2026-12-30 their live
  track counts still matched, except Aesop Bach, which Spotify would not return.
- Playlists marked "live" have no added dates, and no descriptions except
  New Names. The Spotify connector does not return either.
- `live_total` in the JSON is the live track count seen on 2026-12-30. Whether a
  playlist is public on Spotify is recorded only for the "harvest" ones.
- Descriptions are stored as Spotify returned them, HTML included.
- Liked Songs are not included.
- The owners of followed playlists are left out, because this repo is public.
