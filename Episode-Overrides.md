# Episode Overrides

BBC iPlayer does not use standard SxxExx (season/episode) numbering consistently. Some programmes have full series and episode metadata, others only list a position within a series, and many daily or topical shows use air dates instead of episode numbers. This creates a gap between what iPlayer reports and what Sonarr expects (typically TheTVDB numbering).

iplayer-arr bridges that gap with a **4-tier identity resolution chain** and a **per-show overrides system** that lets you correct numbering mismatches without touching the source code.

![Overrides](images/09-overrides.png)

---

## Why Overrides Exist

Sonarr identifies episodes using TheTVDB data -- usually a season number and an episode number (S01E03). BBC iPlayer metadata follows its own conventions:

- A programme might be labelled "Series 2, Episode 5" on iPlayer but "Season 3, Episode 5" on TheTVDB (because TheTVDB counts a pilot or specials series that the BBC does not).
- Daily programmes like news or magazine shows often have no episode number at all -- just an air date.
- Specials (Christmas, Comic Relief, etc.) are frequently numbered differently between the BBC catalogue and TheTVDB.

Without overrides, these mismatches cause Sonarr to reject the Newznab results or file episodes into the wrong season. Overrides give you fine-grained control over how iplayer-arr maps BBC metadata to Sonarr-compatible release titles.

---

## The Resolution Chain

When iplayer-arr generates a Newznab release title for a programme, it walks through four tiers in order. It uses the first tier that produces a valid result.

| Tier | Name | Condition | Title format | Example |
|------|------|-----------|--------------|---------|
| 1 | **Full** | Both `series` and `episode_num` are present | `Show.Name.S02E05.Episode.Title.720p.WEB-DL` | *Ghosts* S05E04 |
| 2 | **Position** | No series/episode pair, but `position` (the episode's index within its series on iPlayer) is available | `Show.Name.S01E03.Episode.Title.720p.WEB-DL` (defaults to S01) | *Rebus* position 3 becomes S01E03 |
| 3 | **Date** | No numbering at all, but an air date exists | `Show.Name.2026.01.15.Episode.Title.720p.WEB-DL` | *Newsnight* aired 15 Jan 2026 |
| 4 | **Manual** | Nothing usable -- title only, no season/episode | `Show.Name.Episode.Title.720p.WEB-DL` | Rarely seen; last resort |

Overrides can **force** an earlier tier to be skipped (e.g. force date-based even when series/episode data exists) or **adjust** the values fed into a tier (e.g. add an offset to the series number).

**Specials handling:** If the episode title matches a known special keyword (e.g. "Christmas Special") and no regular numbering is available, the episode is placed in S00 with an episode number derived from the position or, failing that, the MMDD of the air date.

---

## Override Fields Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| **Show Name** | string | *(required)* | Exact BBC programme title to match. Must match the `name` field from iPlayer metadata precisely. |
| **Date-Based** | boolean | `false` | Force date-based episode numbering (Tier 3) regardless of whether series/episode data is available. The air date is formatted as `YYYY.MM.DD` in the release title. Useful for daily or topical shows. |
| **Force Series** | integer | `0` | Override the series number entirely. When set to a value greater than zero, the BBC series number is replaced with this value. Also used as the season number for position-based (Tier 2) results. |
| **Force Position** | boolean | `false` | Reset series and episode number to zero, forcing the resolver to fall through to Tier 2 (position-based). Useful when BBC metadata has incorrect series/episode numbers but the position index is correct. |
| **Series Offset** | integer | `0` | Add to (or subtract from) the BBC series number. Applied after Force Series. Use a positive value when TheTVDB has more seasons than the BBC (e.g. `+1` if TheTVDB counts a specials season), or a negative value for the reverse. |
| **Episode Offset** | integer | `0` | Add to (or subtract from) the BBC episode number. Applied after all other episode adjustments. |
| **Custom Name** | string | *(empty)* | Replace the programme name in generated Newznab results. Useful when the BBC title does not exactly match the series name in Sonarr/TheTVDB (e.g. BBC uses "Doctor Who" but TheTVDB expects "Doctor Who (2024)"). |

Offsets are applied additively on top of any other adjustments. For example, if you set **Force Series** to `2` and **Series Offset** to `1`, the final series number will be `3`.

---

## Common Scenarios

### Specials numbered differently from TheTVDB

**Problem:** BBC lists a Christmas special as "Series 5, Episode 0" but TheTVDB puts all specials in Season 0 with a different episode number.

**Solution:** Set **Force Position** to `true`. This clears the BBC series/episode data and falls through to position-based resolution, which places the episode based on its position index. If the position index still does not match, combine with **Episode Offset**.

### Daily show where episodes should use date format

**Problem:** A daily magazine programme (e.g. *The One Show*) sometimes has episode numbers in BBC metadata, but Sonarr tracks it by air date.

**Solution:** Tick **Date-Based** to force Tier 3. The release title will use the `YYYY.MM.DD` date format regardless of any series/episode data present in the BBC metadata.

### BBC series number does not match TheTVDB season number

**Problem:** TheTVDB counts a pilot or a specials block as Season 1, so every BBC series number is off by one (BBC "Series 1" = TheTVDB "Season 2").

**Solution:** Set **Series Offset** to `1`. Every programme matching this show name will have its series number incremented by one before the release title is generated.

You can combine this with **Episode Offset** if the episode numbering is also shifted.

### BBC title does not match Sonarr series name

**Problem:** The BBC calls the programme "Casualty" but your Sonarr instance has it listed as "Casualty (UK)".

**Solution:** Set **Custom Name** to `Casualty (UK)`. The release title will use the custom name instead of the BBC programme name, so Sonarr can match it correctly.

---

## Managing Overrides

### Web UI

Navigate to the **Overrides** page from the sidebar. From here you can:

1. **Add** -- Click the *Add Override* button. Fill in the show name (must be an exact match to the BBC programme title) and set whichever fields you need. Click *Save*.
2. **Edit** -- Click the pencil icon on an existing override row. Modify any fields and click *Save*.
3. **Delete** -- Click the bin icon on an existing override row.

Changes take effect immediately for all subsequent Newznab searches. Existing cached results are not retroactively updated; run a fresh search in Sonarr to see the corrected titles.

### REST API

Overrides can also be managed programmatically.

**List all overrides:**

```
GET /api/overrides
```

**Create or update an override:**

```
PUT /api/overrides/{show_name}

{
  "show_name": "Doctor Who",
  "force_date_based": false,
  "force_series_num": 0,
  "force_position": false,
  "series_offset": 1,
  "episode_offset": 0,
  "custom_name": "Doctor Who (2024)"
}
```

The `{show_name}` in the URL path must be URL-encoded if it contains spaces or special characters (e.g. `Doctor%20Who`).

**Delete an override:**

```
DELETE /api/overrides/{show_name}
```

All endpoints return JSON. A successful PUT returns the saved override object. A successful DELETE returns a 204 with no body.
