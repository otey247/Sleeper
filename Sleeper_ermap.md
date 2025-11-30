# Sleeper API Entity Mapping Document

This document outlines the relational structure of the Sleeper API. It maps how specific identifiers (IDs) returned in one endpoint correspond to fields in other endpoints.

## 1. High-Level Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USER ||--o{ ROSTER : "owns (via owner_id)"
    USER ||--o{ LEAGUE : "joins (via user_id)"
    USER ||--o{ DRAFT_PICK : "selects (via picked_by)"
    LEAGUE ||--|{ ROSTER : "contains"
    LEAGUE ||--|{ MATCHUP : "generates"
    LEAGUE ||--o{ DRAFT : "hosts"
    ROSTER ||--o{ MATCHUP : "participates in"
    ROSTER ||--o{ PLAYER : "holds (via player_id)"
    DRAFT ||--|{ DRAFT_PICK : "contains"
    DRAFT_PICK }|--|| PLAYER : "selects"
    TRANSACTION }|--|{ ROSTER : "involves"
```

---

## 2. Entity: User
**Primary Identifier:** `user_id` (String, e.g., `"12345678"`)
**Source Endpoint:** `GET /user/<username>`

The User ID represents a human account. It is consistent across all leagues and seasons.

| Endpoint Context | JSON Field Name | Description |
| :--- | :--- | :--- |
| **User Profile** | `user_id` | The primary key. |
| **League Users** | `user_id` | Identifies a member of the league. |
| **Rosters** | `owner_id` | **Crucial Mapping:** The `owner_id` on a roster object is the `user_id` of the person managing that team. |
| **Draft (Specific)** | `draft_order` (keys) | The keys in the `draft_order` object are `user_id`s, mapping to draft slot numbers. |
| **Draft Picks** | `picked_by` | The `user_id` of the person who physically made the selection (can be empty if auto-picked). |
| **Transactions** | `creator` | The `user_id` of the person who proposed the trade or waiver move. |

---

## 3. Entity: Roster (Team)
**Primary Identifier:** `roster_id` (Integer, e.g., `1`, `2`)
**Source Endpoint:** `GET /league/<league_id>/rosters`

The Roster ID represents a specific team *within a specific league*.
> **Note:** `roster_id` is usually a small integer (1-12), whereas `user_id` is a long string. Do not confuse them.

| Endpoint Context | JSON Field Name | Description |
| :--- | :--- | :--- |
| **Roster** | `roster_id` | The primary key within the league scope. |
| **Matchups** | `roster_id` | Identifies which team achieved the points/stats in a weekly matchup. |
| **Playoff Bracket** | `t1`, `t2`, `w`, `l` | These integer fields represent the `roster_id` participating in, winning, or losing a playoff match. |
| **Transactions** | `roster_ids` (Array) | A list of `roster_id`s involved in the trade/waiver. |
| **Transactions** | `consenter_ids` | List of `roster_id`s who approved the transaction. |
| **Traded Picks** | `roster_id` | The `roster_id` of the **original** owner of the pick. |
| **Traded Picks** | `owner_id` | The `roster_id` of the **current** owner of the pick. |
| **Draft (Specific)** | `slot_to_roster_id` (values)| Maps a draft slot (1, 2, 3...) to a `roster_id`. |
| **Draft Picks** | `roster_id` | The team (`roster_id`) that the player was assigned to. |

---

## 4. Entity: Player
**Primary Identifier:** `player_id` (String, e.g., `"1042"`, `"CAR"`)
**Source Endpoint:** `GET /players/nfl`

The Player ID represents an NFL athlete or Defense.

| Endpoint Context | JSON Field Name | Description |
| :--- | :--- | :--- |
| **All Players** | `key` | The keys of the huge JSON object are the `player_id`s. |
| **Roster** | `players` (Array) | List of `player_id` strings on the bench + starting lineup. |
| **Roster** | `starters` (Array) | List of `player_id` strings in starting slots. |
| **Matchups** | `players`, `starters` | Same as roster, but specific to that week's lineup. |
| **Draft Picks** | `player_id` | The specific player selected. |
| **Transactions** | `adds` (keys) | Keys are `player_id`s added to a roster. |
| **Transactions** | `drops` (keys) | Keys are `player_id`s removed from a roster. |
| **Trending** | `player_id` | The ID of the trending player. |

---

## 5. Entity: League
**Primary Identifier:** `league_id` (String)
**Source Endpoint:** `GET /league/<league_id>`

| Endpoint Context | JSON Field Name | Description |
| :--- | :--- | :--- |
| **League** | `league_id` | Primary Key. |
| **League** | `previous_league_id` | Links to the `league_id` of the previous year (for history chains). |
| **Draft** | `league_id` | Links the draft back to the league it belongs to. |
| **Rosters** | `league_id` | Validation field confirming the roster belongs to this league. |

---

## 6. Entity: Draft
**Primary Identifier:** `draft_id` (String)
**Source Endpoint:** `GET /draft/<draft_id>`

| Endpoint Context | JSON Field Name | Description |
| :--- | :--- | :--- |
| **Draft** | `draft_id` | Primary Key. |
| **League** | `draft_id` | The specific draft currently associated with the league settings. |
| **Draft Picks** | `draft_id` | Validation field links specific picks to the draft. |

---

## 7. Common Confusion Points (FAQ)

### `user_id` vs `roster_id`
*   **User ID** is a global account ID (long string).
*   **Roster ID** is a league-specific Team ID (short integer).
*   **Linking them:** You must iterate through `GET /league/<id>/rosters`. Find the object where `owner_id` matches your target `user_id`. The `roster_id` in that object is their team ID for that specific league.

### `owner_id` context
*   In the **Roster Object**, `owner_id` refers to a **User ID** (String).
*   In the **Traded Picks Object**, `owner_id` refers to a **Roster ID** (Integer).

### `starters` vs `players`
*   In **Rosters** and **Matchups**, the `players` array contains **ALL** players on the team (Starters + Bench + IR).
*   The `starters` array contains **ONLY** the active starting lineup.
*   **To find the bench:** Calculate `players` array minus `starters` array.
