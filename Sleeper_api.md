# Sleeper API Documentation

**Introduction**

The Sleeper API is a read-only HTTP API that is free to use and allows access to a user's leagues, drafts, and rosters.

*   **No API Token is necessary**, as you cannot modify contents via this API.
*   **Rate Limits:** Be mindful of the frequency of calls. A general rule is to stay under **1000 API calls per minute**, otherwise, you risk being IP-blocked.

---

## User

We do not perform authentication as our API is read-only and only contains league information. Via the user resource, you can GET the user object by either providing the username or `user_id` of the user.

> **Note:** The username of a user can change over time, so if you are storing information, you'll want to hold onto the `user_id`.

### Get User

**HTTP Request**

```http
GET https://api.sleeper.app/v1/user/<username>
GET https://api.sleeper.app/v1/user/<user_id>
```

**Example**

```bash
# With shell, you can just curl the username or user_id
curl "https://api.sleeper.app/v1/user/sleeperuser"
curl "https://api.sleeper.app/v1/user/12345678"
```

**JSON Response**

```json
{
  "username": "sleeperuser",
  "user_id": "12345678",
  "display_name": "SleeperUser",
  "avatar": "cc12ec49965eb7856f84d71cf85306af"
}
```

---

## Avatars

Users and leagues have avatar images. There are thumbnail and full-size images for each avatar.

*   **Full size URL:** `https://sleepercdn.com/avatars/<avatar_id>`
*   **Thumbnail URL:** `https://sleepercdn.com/avatars/thumbs/<avatar_id>`

---

## Leagues

### Get all leagues for user

This endpoint retrieves all leagues.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/user/<user_id>/leagues/<sport>/<season>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `user_id` | The numerical ID of the user. |
| `sport` | We only support "nfl" right now. |
| `season` | Season can be 2017, 2018, etc... |

**Example**

```bash
curl "https://api.sleeper.app/v1/user/<user_id>/leagues/nfl/2018"
```

**JSON Response**

```json
[
  {
    "total_rosters": 12,
    "status": "pre_draft", // can also be "drafting", "in_season", or "complete"
    "sport": "nfl",
    "settings": { ... },
    "season_type": "regular",
    "season": "2018",
    "scoring_settings": { ... },
    "roster_positions": [ ... ],
    "previous_league_id": "198946952535085056",
    "name": "Sleeperbot Friends League",
    "league_id": "289646328504385536",
    "draft_id": "289646328508579840",
    "avatar": "efaefa889ae24046a53265a3c71b8b64"
  },
  ...
]
```

### Get a specific league

This endpoint retrieves a specific league.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `league_id` | The ID of the league to retrieve |

**Example**

```bash
curl "https://api.sleeper.app/v1/league/<league_id>"
```

### Getting rosters in a league

This endpoint retrieves all rosters in a league.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/rosters
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `league_id` | The ID of the league to retrieve rosters from |

**JSON Response**

```json
[
  {
    "starters": ["2307", "2257", "4034", "147", "642", "4039", "515", "4149", "DET"],
    "settings": {
      "wins": 5,
      "waiver_position": 7,
      "waiver_budget_used": 0,
      "total_moves": 0,
      "ties": 0,
      "losses": 9,
      "fpts_decimal": 78,
      "fpts_against_decimal": 32,
      "fpts_against": 1670,
      "fpts": 1617
    },
    "roster_id": 1,
    "reserve": [],
    "players": ["1046", "138", "147", "2257", "2307", ...],
    "owner_id": "188815879448829952",
    "league_id": "206827432160788480"
  },
  ...
]
```

### Getting users in a league

This endpoint retrieves all users in a league. This also includes each user's `display_name`, `avatar`, and their `metadata` which sometimes includes a nickname they gave their team.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/users
```

**JSON Response**

```json
[
  {
    "user_id": "<user_id>",
    "username": "<username>",
    "display_name": "<display_name>",
    "avatar": "1233456789",
    "metadata": {
      "team_name": "Dezpacito"
    },
    "is_owner": true   // is commissioner (there can be multiple commissioners)
  },
  ...
]
```

### Getting matchups in a league

This endpoint retrieves all matchups in a league for a given week. Each object in the list represents one team. The two teams with the same `matchup_id` match up against each other.

*   `starters` is an ordered list of player_ids.
*   `players` is a list of all player_ids in this matchup (including bench).
*   The bench can be deduced by removing the `starters` from the `players` field.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/matchups/<week>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `league_id` | The ID of the league to retrieve matchups from |
| `week` | The week these matchups take place |

**JSON Response**

```json
[
  {
    "starters": ["421", "4035", "3242", "2133", "2449", "4531", "2257", "788", "PHI"],
    "roster_id": 1,
    "players": ["1352", "1387", "2118", "2133", "2182", "223", ...],
    "matchup_id": 2,
    "points": 20.0, // total points for team based on league settings
    "custom_points": null // if commissioner overrides points manually
  },
  ...
]
```

### Getting the playoff bracket

This endpoint retrieves the playoff bracket for a league for 4, 6, and 8 team playoffs. Each row represents a matchup between 2 teams.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/winners_bracket
GET https://api.sleeper.app/v1/league/<league_id>/losers_bracket
```

**Fields**

| Field | Type | Description |
| :--- | :--- | :--- |
| `r` | int | The round for this matchup, 1st, 2nd, 3rd round, etc. |
| `m` | int | The match id of the matchup, unique for all matchups within a bracket. |
| `t1` | int | The roster_id of a team in this matchup OR `{w: 1}` which means the winner of match id 1. |
| `t2` | int | The roster_id of the other team in this matchup OR `{l: 1}` which means the loser of match id 1. |
| `w` | int | The roster_id of the winning team, if the match has been played. |
| `l` | int | The roster_id of the losing team, if the match has been played. |
| `t1_from` | object | Where t1 comes from, either winner or loser of the match id, necessary to show bracket progression. |
| `t2_from` | object | Where t2 comes from, either winner or loser of the match id, necessary to show bracket progression. |

**JSON Response**

```json
[
  { "r": 1, "m": 1, "t1": 3, "t2": 6, "w": null, "l": null },
  { "r": 2, "m": 3, "t1": 1, "t2": null, "t2_from": { "w": 1 }, "w": null, "l": null },
  ...
]
```

### Get transactions

This endpoint retrieves all free agent transactions, waivers, and trades.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/transactions/<round>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `league_id` | The ID of the league to retrieve picks for |
| `round` | The week you want to pull from |

**JSON Response**

```json
[
  {
    "type": "trade",
    "transaction_id": "434852362033561600",
    "status": "complete",
    "roster_ids": [2, 1],
    "leg": 1,
    "draft_picks": [
      {
        "season": "2019",
        "round": 5,
        "roster_id": 1,
        "previous_owner_id": 1,
        "owner_id": 2
      }
    ],
    "creator": "160000000000000000",
    "consenter_ids": [2, 1],
    "waiver_budget": [
      {
        "sender": 2,
        "receiver": 3,
        "amount": 55
      }
    ]
  },
  ...
]
```

### Get traded picks

This endpoint retrieves all traded picks in a league, including future picks.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/traded_picks
```

**JSON Response**

```json
[
  {
    "season": "2019",        // which season the pick is for
    "round": 5,              // which round the pick is
    "roster_id": 1,          // roster_id of ORIGINAL owner
    "previous_owner_id": 1,  // roster_id of the previous owner
    "owner_id": 2,           // roster_id of current owner
  },
  ...
]
```

### Get NFL state

This endpoint returns information about the current state for any sport.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/state/<sport>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `sport` | `nfl`, `nba`, `lcs`, etc... |

**JSON Response**

```json
{
  "week": 2,
  "season_type": "regular",
  "season_start_date": "2020-09-10",
  "season": "2020",
  "previous_season": "2019",
  "leg": 2,
  "league_season": "2021",
  "league_create_season": "2021",
  "display_week": 3
}
```

---

## Drafts

### Get all drafts for user

This endpoint retrieves all drafts by a user.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/user/<user_id>/drafts/<sport>/<season>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `user_id` | The numerical ID of the user. |
| `sport` | We only support "nfl" right now. |
| `season` | Season can be 2017, 2018, etc... |

**Example**

```bash
curl "https://api.sleeper.app/v1/user/<user_id>/drafts/nfl/2018"
```

### Get all drafts for a league

This endpoint retrieves all drafts for a league. Keep in mind that a league can have multiple drafts, especially dynasty leagues. Drafts are sorted by most recent to earliest.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/league/<league_id>/drafts
```

### Get a specific draft

This endpoint retrieves a specific draft.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/draft/<draft_id>
```

**JSON Response**

```json
{
  "type": "snake",
  "status": "complete",
  "start_time": 1515700800000,
  "sport": "nfl",
  "settings": { ... },
  "metadata": { ... },
  "league_id": "257270637750382592",
  "draft_order": {
    "12345678": 1,
    "23434332": 2
  },
  "slot_to_roster_id": {
    "1": 10,
    "2": 3
  },
  "draft_id": "257270643320426496"
}
```

### Get all picks in a draft

This endpoint retrieves all picks in a draft.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/draft/<draft_id>/picks
```

**JSON Response**

```json
[
  {
    "player_id": "2391",
    "picked_by": "234343434",
    "roster_id": "1",
    "round": 5,
    "draft_slot": 5,
    "pick_no": 1,
    "metadata": { ... },
    "is_keeper": null,
    "draft_id": "257270643320426496"
  },
  ...
]
```

### Get traded picks in a draft

This endpoint retrieves all traded picks in a draft.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/draft/<draft_id>/traded_picks
```

---

## Players

Since rosters and draft picks contain Player IDs which look like "1042", "2403", "CAR", etc, you will need to know what those IDs map to. The `/players` call provides you the map necessary to look up any player.

> **Warning:** Please use this call sparingly, as it is intended only to be used once per day at most to keep your player IDs updated. The average size of this query is 5MB. You should save this information on your own servers.

### Fetch all players

**HTTP Request**

```http
GET https://api.sleeper.app/v1/players/nfl
```

**JSON Response**

```json
{
  "3086": {
    "hashtag": "#TomBrady-NFL-NE-12",
    "depth_chart_position": 1,
    "status": "Active",
    "sport": "nfl",
    "fantasy_positions": ["QB"],
    "number": 12,
    "search_last_name": "brady",
    "injury_start_date": null,
    "weight": "220",
    "position": "QB",
    "practice_participation": null,
    "sportradar_id": "",
    "team": "NE",
    "last_name": "Brady",
    "college": "Michigan",
    "fantasy_data_id": 17836,
    "injury_status": null,
    "player_id": "3086",
    "height": "6'4\"",
    "search_full_name": "tombrady",
    "age": 40,
    "stats_id": "",
    "birth_country": "United States",
    "espn_id": "",
    "search_rank": 24,
    "first_name": "Tom",
    "depth_chart_order": 1,
    "years_exp": 14,
    "rotowire_id": null,
    "rotoworld_id": 8356,
    "search_first_name": "tom",
    "yahoo_id": null
  },
  ...
}
```

### Trending Players

You can use this endpoint to get a list of trending players based on adds or drops in the past 24 hours.

> Please give attribution to Sleeper if you are using our trending data.

**HTTP Request**

```http
GET https://api.sleeper.app/v1/players/<sport>/trending/<type>?lookback_hours=<hours>&limit=<int>
```

**URL Parameters**

| Parameter | Description |
| :--- | :--- |
| `sport` | The sport, such as `nfl` |
| `type` | Either `add` or `drop` |
| `lookback_hours` | Number of hours to look back (default is 24) - optional |
| `limit` | Number of results you want, (default is 25) - optional |

**Example**

```bash
curl "https://api.sleeper.app/v1/players/nfl/trending/add"
```

**JSON Response**

```json
[
  {
    "player_id": "1111", // the player_id
    "count": 45         // number or adds
  },
  ...
]
```

**Embed Code**

If you'd like to embed our trending list on your website or blog:

```html
<iframe src="https://sleeper.app/embed/players/nfl/trending/add?lookback_hours=24&limit=25" width="350" height="500" allowtransparency="true" frameborder="0"></iframe>
```

---

## Errors

The Sleeper API uses the following error codes:

| Code | Meaning |
| :--- | :--- |
| **400** | Bad Request -- Your request is invalid. |
| **404** | Not Found -- The specified kitten could not be found. |
| **429** | Too Many Requests -- You're requesting too many kittens! Slow down! |
| **500** | Internal Server Error -- We had a problem with our server. Try again later. |
| **503** | Service Unavailable -- We're temporarily offline for maintenance. Please try again later. |
