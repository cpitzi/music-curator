# data/harvests/

The **committed roll-up** landing for the periodic Spotify harvest. See
[`../../harvest/`](../../harvest/) for the harvester and
[`../../roadmap/spotify-data-availability.md`](../../roadmap/spotify-data-availability.md)
for what Spotify exposes.

## What lands here vs. in the queue

- **Raw daily snapshots do NOT live here, and are not files on any share.** The
  daily producer publishes each snapshot to a **durable Redis queue** (list
  `spotify:harvests`) on the n8n box, where it buffers until the monthly
  roll-up.
- **This folder holds the monthly roll-up** — a compact per-artist aggregate
  (`YYYY-MM.json`: play/appearance counts, first/last seen, which top-ranges an
  artist showed up in) committed by the roll-up workflow's **GitHub node** after
  it drains the queue. So the repo carries a versioned, diffable trail of
  rotation drift over time, without the raw per-day bulk.

## Status

**Stopped since 2026-08-17** (see *Roll-ups built outside the consumer* below).
While it ran, the daily → Redis producer and the monthly consumer were active on
the n8n box and verified end-to-end. The consumer commits each `YYYY-MM.json`
here via an auto-merged PR (direct-to-`main` is blocked by a ruleset). The first
roll-up, `2026-07.json`, landed this way. See the
[harvest README's Status](../../harvest/README.md#status).

## Roll-ups built outside the consumer

The harvester stack stopped on 2026-08-17 (the n8n move to k3s left Redis and
the Spotify environment behind; tracked in lentago/osmunda#27). Two files here
were built outside the consumer, in a Claude Code session on 2026-12-18, with
the consumer's own aggregation code from
[`../../harvest/gen_rollup.py`](../../harvest/gen_rollup.py), run locally:

- **`2026-08.json`** rolls up the 17 daily snapshots (2026-08-01 to 2026-08-17)
  recovered from the stopped Redis volume's append-only log. It is the file the
  2026-09-01 consumer run would have committed.
- **`2026-12.json`** rolls up a single on-demand snapshot taken 2026-12-19 UTC.
  With one snapshot day its `new_follow` and `unfollowed` fields carry no
  information. Read follow changes by diffing its `followed` set against
  `2026-08.json`. If the consumer is running again by 2027-01-01, its own
  `2026-12.json` replaces this one.

**September, October and November 2026 have no roll-ups**, and the Web API
cannot rebuild them: `recently-played` holds only the last 50 plays. Per-play
history for that gap comes only from a fresh GDPR Extended Streaming History
export.

## These are inputs, not the inventory

Nothing here rewrites [`../music-inventory.json`](../music-inventory.json).
Folding a harvest into the curated inventory is a separate, deliberate,
human-in-the-loop step: new signals update `tagged` / `anchor` / the future
`rotation` field and append genuinely new artists, but **never silently
resurrect discarded entries**; name drift is reconciled with the Phase-2 dedup
logic.
