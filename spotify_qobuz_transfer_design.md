# Design Document
## Local-Only Spotify ↔ Qobuz Playlist & Track Transfer Tool (Linux)

---

## 1) Overview

### Purpose
This application allows a user to authenticate with **Spotify** and **Qobuz**, browse playlists and tracks from both services **side-by-side**, and selectively transfer playlists and/or individual tracks between the two platforms.

The tool operates **entirely locally on Linux**, stores no data in the cloud, and provides transparent preview, matching, and review before any changes are written to the destination service.

---

## 2) Goals & Non-Goals

### Goals
- Local-only desktop application for Linux  
- Side-by-side GUI showing Spotify and Qobuz libraries  
- Selective transfer of:
  - Entire playlists
  - Arbitrary sets of individual tracks  
- Deterministic, reviewable matching with manual overrides  
- Robust, file-explorer-style selection behavior for large lists  

### Non-Goals
- Continuous synchronization (“keep in sync”)
- Audio file downloading or re-uploading
- Mobile or web deployment
- Social, collaborative, or sharing features

---

## 3) Platform & Architecture

### Target Platform
- Linux desktop (GNOME / KDE compatible)
- Single-user, local execution

### Deployment Model
- Single desktop application
- No remote backend
- No third-party servers beyond Spotify/Qobuz APIs

### Recommended Stack
- **GUI**: Tauri + React  
- **Backend (embedded)**:
  - Node.js or Rust module
  - Exposes internal APIs to the GUI layer
- **Database**: SQLite
- **Secrets storage**:
  - OS keyring (libsecret) where available
  - Encrypted local vault fallback

---

## 4) High-Level Architecture

### Components
1. **GUI Client**
   - Renders playlists and track tables
   - Manages selection state and user interactions
2. **Service Connectors**
   - SpotifyConnector
   - QobuzConnector
3. **Matching Engine**
   - Produces candidate matches with confidence scores
4. **Transfer Engine**
   - Executes playlist creation and track insertion
5. **Persistence Layer**
   - Caches metadata
   - Stores transfer sessions and mapping results

---

## 5) Authentication

### Spotify
- OAuth 2.0 Authorization Code with PKCE
- Refresh token stored encrypted locally

### Qobuz
- Authentication via supported API mechanism
- Credentials/tokens stored encrypted
- Auth abstraction layer required to allow future changes

---

## 6) Core User Interface

### Layout
- **Left column**: Spotify
- **Right column**: Qobuz
- **Center toolbar**:
  - Direction toggle (Spotify → Qobuz / Qobuz → Spotify)
  - Preview transfer
  - Execute transfer
  - Clear selections

### Each Service Column Contains
- Playlist list (searchable, sortable)
- Track table for selected playlist(s)
- Selection summary:
  ```
  Selected: 42 (18 visible)
  ```

---

## 7) Selection & Interaction Requirements (Authoritative)

This section defines **mandatory behavior**. No deviation is allowed.

### 7.1 Persistent Multi-Selection (Tracks)

**R1. Persistent Selection**
- Track selections must persist until explicitly cleared.
- Clicking a track must not clear existing selections.
- Multiple disjoint selections must be supported.

### 7.2 Shift-Click Range Selection

**R2. Shift-Click Range**
- Clicking a track establishes an anchor.
- Shift-clicking another track must select all tracks between anchor and clicked track, inclusive.
- Range is determined by the **current visible ordering**.
- The clicked track becomes the new anchor.

### 7.3 Ctrl-Click Toggle Selection

**R3. Ctrl-Click Toggle**
- Ctrl-click must toggle a track’s selection state.
- Other selections must remain unchanged.
- Ctrl-click must update the anchor.

### 7.4 Keyboard Range Expansion

**R4. Shift + Arrow Keys**
- Shift + Up/Down Arrow must expand or contract the selection range.
- The anchor remains fixed.
- Uses current visible ordering.

### 7.5 Clearing Selections

**R5. Escape Clears**
- Pressing Escape must:
  - Clear all track selections on the active side
  - Reset the anchor

**R6. Clear Selections Button**
- A visible “Clear selections” button must exist.
- It must clear all selections and reset the anchor.

### 7.6 Persistence Across UI Changes

**R7. Persistence Across Sort / Filter / Search**
- Selections must persist when:
  - Sorting
  - Filtering
  - Searching
- Tracks not currently visible remain selected and reappear selected.

**R8. Visible vs Total Counts**
- UI must display both:
  - Total selected count
  - Visible selected count

### 7.7 Anchor & Ordering Rules
- Anchor updates on click, ctrl-click, or shift-range completion
- Clearing selections clears the anchor
- All range operations use **visible ordering**, not original playlist order

### 7.8 Playlist Selection (If Multi-Select Enabled)
If playlist multi-selection exists, it must follow **all rules above**, identically.

### 7.9 Prohibited Behaviors
The following are explicitly disallowed:
- Clearing selections on single click
- Shift-click replacing selections instead of extending
- Losing selections during sort/filter/search
- Background clicks clearing selections
- Virtualization breaking range selection

---

## 8) Transfer Semantics

### Selection Precedence
1. If playlist selections exist → transfer playlists
2. Else if track selections exist → transfer tracks
3. Else → prompt user to select items

### Transfer Options
- Create new playlist on destination
- Merge into existing playlist
- Skip duplicates

---

## 9) Matching Engine

### Matching Strategy
- Prefer ISRC where available
- Fallback to metadata similarity:
  - Title
  - Artist
  - Album
  - Duration tolerance

### Confidence Thresholds
- ≥ 0.90 → High confidence
- 0.75–0.89 → Review required
- < 0.75 → No match

### Review UI
- Categorized match lists
- Manual override via destination search
- Explicit “skip” handling

---

## 10) Data Model (Simplified)

### Core Entities
- Account
- Playlist
- Track
- TransferSession
- TrackMapping

All entities stored locally in SQLite.

---

## 11) Error Handling & Reliability

- Token refresh and re-auth handling
- Rate-limit backoff
- Partial failure tolerance
- Detailed transfer summary and exports

---

## 12) Security & Privacy

- Encrypted secrets at rest
- No outbound telemetry
- Explicit disconnect wipes credentials
- Logs redact sensitive data

---

## 13) Testing Requirements

- Unit tests for:
  - Selection logic
  - Matching logic
- Integration tests with mocked APIs
- Manual acceptance for:
  - Large playlists
  - Heavy filtering + selection
  - Partial catalog mismatch

---

## 14) Milestones

### MVP
- Auth both services
- Side-by-side browsing
- Playlist transfer with preview
- Full selection system

### v1.1
- Track-only transfers
- Batch playlist selection
- Improved duplicate detection
