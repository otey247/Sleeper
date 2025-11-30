# Sleeper API Reference

This repository contains detailed documentation and entity relationship mappings for the **Sleeper Fantasy Football API**. It serves as a comprehensive guide for developers looking to integrate with Sleeper's read-only HTTP API.

## Repository Structure

```text
└── ./
    ├── Sleeper_api.md      # Core API endpoint documentation
    └── Sleeper_ermap.md    # Entity relationship diagrams and ID mapping logic

Overview
The Sleeper API is a free, read-only interface that requires no authentication token. It allows access to users, leagues, drafts, rosters, and matchups.
 * Base URL: https://api.sleeper.app/v1/
 * Authentication: None required (Read-Only)
 * Rate Limits: ~1000 calls per minute (IP-based)
Documentation Contents
1. API Endpoints (Sleeper_api.md)
This file covers the technical specifications for HTTP requests and JSON responses. Key resources include:
 * User: Fetch user IDs and avatars.
 * Leagues: Retrieve league settings, rosters, matchups, and playoff brackets.
 * Drafts: Access draft results, picks, and traded picks.
 * Players: Download the comprehensive NFL player database and trending data.
 * Transactions: View waivers, free agent moves, and trades.
2. Entity Mapping (Sleeper_ermap.md)
This file explains the relational structure of the data. It is essential for understanding how to link data across different endpoints.
Key Concepts Covered:
 * High-Level ERD: Visualizing connections between Users, Leagues, Rosters, and Drafts.
 * ID Disambiguation: Detailed explanation of the difference between user_id (Global Account String) and roster_id (League-Specific Integer).
 * Field Mapping: How to trace a player_id from a draft pick to a roster, or a transaction_id to a specific team.
Quick Start Examples
Get a User
You can look up a user by username or ID.
curl "[https://api.sleeper.app/v1/user/sleeperuser](https://api.sleeper.app/v1/user/sleeperuser)"

Fetch League Rosters
To get all teams in a specific league:
curl "[https://api.sleeper.app/v1/league/](https://api.sleeper.app/v1/league/)<league_id>/rosters"

Get All NFL Players
> Note: This endpoint returns a large JSON object (~5MB). It is recommended to call this once per day and cache the result.
> 
curl "[https://api.sleeper.app/v1/players/nfl](https://api.sleeper.app/v1/players/nfl)"

Common Pitfalls
Refer to Sleeper_ermap.md for details, but keep these common confusion points in mind:
 * Context Matters: In the Roster object, owner_id is a User ID (String). In the Traded Picks object, owner_id is a Roster ID (Integer).
 * Bench Players: The API does not explicitly separate bench players. You must calculate the bench by removing the starters array from the players array.
 * Data Persistence: Usernames change; always store the user_id for long-term data persistence.
Disclaimer
This documentation is for the public, read-only Sleeper API. This repository is not officially affiliated with Sleeper.

