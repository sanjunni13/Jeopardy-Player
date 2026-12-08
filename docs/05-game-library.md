# Game Library System

## Purpose

The Game Library is the central hub where users browse, search, filter, and manage their collection of Jeopardy games. It aggregates game metadata with rating summaries, favorite status, and play statistics — providing a complete view of every available game along with tools to discover, organize, and start playing them.

## Architecture Overview

```
GameLibraryPage.tsx
    │
    ├── Fetches game records from `games` table (paginated, 30 per page)
    ├── Fetches rating summaries via fetchGameRatings()
    ├── Fetches favorites via fetchFavorites()
    │
    ├── Server-side ilike search
    ├── Infinite scroll via IntersectionObserver
    ├── Sorting via gameSorting.ts
    │
    ├── GameDetailsDialog.tsx (modal with full game info + edit button for owners)
    └── RandomGamePicker (useRandomGamePicker hook)
```

### Data Model

```typescript
interface GameRecord {
  id: string
  game_name: string
  total_rounds: number
  times_played: number
  winners: string[]
  created_by: number | null      // FK → players.id
  source: string | null
  high_score: number | null
  high_score_player: string | null
  creator_name: string | null    // Joined from players table
}

// Extended with rating data for library display
interface GameRecordWithRating extends GameRecord {
  averageRating: number | null   // null if no ratings
  ratingCount: number
}
```

## Key Files

| File | Responsibility |
|------|---------------|
| `src/routes/pages/GameLibraryPage.tsx` | Main library page with search, sort, filter, edit flow |
| `src/components/GameDetailsDialog.tsx` | Modal showing full game details; includes Edit button for the game's creator |
| `src/components/GameDetailsDialog.css` | Dialog styling |
| `src/components/EditGameDialog.tsx` | Confirmation dialog for the edit-game flow (warns about data loss) |
| `src/utils/gameSorting.ts` | Sorting logic for game lists |
| `src/utils/gameNameUtils.ts` | Game name formatting and display utilities |
| `src/utils/gameApi.ts` | `saveGame()`, `updateGameStats()`, `incrementTimesPlayed()` |
| `src/utils/settingsApi.ts` | `editGame()` — converts a published game into a draft for re-editing |
| `src/hooks/useRandomGamePicker.ts` | Random game selection logic |

## Search

The library uses **server-side `ilike` search** via Supabase. As the user types, a debounced query fetches matching games directly from the database — no client-side filtering needed for the name search.

**Searchable fields**: Game name (via `ilike` pattern match).

**Behavior**:
- Results debounce 300 ms after the last keystroke
- Results reset to page 0 on each new search term
- An ×-clear button appears when the input has text

## Sorting (`gameSorting.ts`)

Available sort options:
- Default (newest first)
- Highest Rated
- Most Played

Sorting is performed client-side on the currently loaded page of games.

## Game Statistics

The following stats are tracked and updated after each game via `updateGameStats()`:

- `times_played` — Incremented after every completed game
- `winners` — Array of winner names appended after each game
- `high_score` — Highest individual score ever achieved
- `high_score_player` — Name of the high score holder

### Update Flow

```
Game Over → updateGameStats(gameId, players, winnerNames)
    │
    ├── Fetch current game row
    ├── Increment times_played
    ├── Append winnerNames to winners[]
    ├── Check if any player beat high_score
    └── Update games table
```

For co-op games, only `times_played` is incremented (via `incrementTimesPlayed()`), since individual rankings don't apply.

## Game Details Dialog

A modal that displays comprehensive information about a game:
- Game name, creator, source
- Number of rounds, times played
- High score and holder
- Average rating with star display
- Winner history
- Play / Delete actions

## Random Game Picker

The `useRandomGamePicker` hook provides a "surprise me" feature that selects a random game from the user's library. Useful for when users can't decide what to play.

## Editing a Published Game (from the Library)

Authenticated users can edit their own published games directly from the Game Library, without going through the Settings page.

### Trigger
When the authenticated user clicks a game card they own, the **Game Details** dialog shows an **Edit Game** button alongside the Play/Cancel buttons.

### Flow
1. User clicks **Edit Game** in the details dialog.
2. The details dialog closes and the **Edit Published Game** confirmation modal appears, warning that all associated data (play history, ratings, favorites) will be permanently deleted.
3. On confirm:
   - `editGame(gameId, gameName, authUuid)` from `settingsApi.ts` runs the full edit conversion (download → draft → delete original).
   - The game is removed from the library grid immediately (optimistic update).
   - The user is navigated to `/home/create/builder/$draftId`.
4. On error, a toast shows the reason and the library is left unchanged.

### Ownership Detection
The **Edit Game** button is only shown when `game.created_by === profile.playerId` — i.e., the integer player ID on the game row matches the authenticated user's player profile ID.

## Dependencies

| Package | Usage |
|---------|-------|
| `@supabase/supabase-js` | Database queries for games table |

## Related UI Components

- `src/routes/pages/GameLibraryPage.tsx` — Main page: grid/list view, search bar, sort controls
- `src/components/GameDetailsDialog.tsx` — Full game info modal; shows Edit button for game owners
- `src/components/EditGameDialog.tsx` — Confirmation dialog for the edit-game flow
- `src/components/AverageRatingBadge.tsx` — Star rating display on game cards
- `src/components/FavoriteToggle.tsx` — Heart icon to favorite/unfavorite
- `src/components/StarRating.tsx` — Interactive star rating input
- `src/components/DeleteGameDialog.tsx` — Confirmation dialog for game deletion
- `src/components/GameCard.tsx` (in `src/components/game/`) — Card representation of a game in the library grid

## UX Interactions

- **Browse**: Games displayed in a responsive grid with cards showing name, rating, rounds, times played
- **Search**: Debounced server-side search via input field at the top of the library
- **Sort**: Dropdown selector for sort field (Default, Highest Rated, Most Played)
- **Details**: Clicking a game card opens the details dialog
- **Favorite**: Heart toggle on each card for quick add/remove from favorites
- **Rate**: Star rating accessible from the details dialog or post-game prompt
- **Random Pick**: Button to randomly select a game from the library
- **Edit**: "Edit Game" button in the details dialog (visible only to the game's creator); opens the edit-game confirmation flow
- **Play**: "Play" button in details dialog navigates to game page
