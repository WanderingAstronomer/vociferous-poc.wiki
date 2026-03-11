# UI Views Overview

This page documents the frontend architecture: navigation system, shared components, reactive stores, and the Svelte 5 patterns used throughout.

---

## Frontend Stack

| Layer | Technology |
|-------|------------|
| **Framework** | Svelte 5 with Runes (`$state`, `$derived`, `$effect`) |
| **Styling** | Tailwind CSS v4 + CSS custom properties |
| **Build** | Vite |
| **Language** | TypeScript (strict mode) |
| **Icons** | lucide-svelte |

### Key Files

| File | Purpose |
|------|---------|
| `frontend/src/App.svelte` | Root component, view router, WebSocket setup |
| `frontend/src/main.ts` | Entry point, mounts App |
| `frontend/src/app.css` | Design tokens and global styles |

---

## View System

Vociferous uses a **single-page application** pattern. One view is active at a time, rendered inside the main content area beside the icon rail.

### View IDs

```typescript
type ViewId = "transcribe" | "transcripts" | "settings" | "refine" | "user" | "edit"
```

### View Files

| ID | File | Purpose |
|----|------|---------|
| `transcribe` | `TranscribeView.svelte` | Recording workspace |
| `transcripts` | `TranscriptsView.svelte` | Browse, search, manage transcripts |
| `refine` | `RefineView.svelte` | SLM refinement workspace |
| `edit` | `EditView.svelte` | Focused text editor |
| `settings` | `SettingsView.svelte` | Configuration hub |
| `user` | `UserView.svelte` | Analytics dashboard |

---

## Navigation

### IconRail

The `IconRail` component provides persistent vertical navigation:

**Top section (primary views):**
- Microphone → Transcribe
- List → Transcripts
- Sparkles → Refine (hidden if refinement disabled)

**Bottom section (utility views):**
- User → User analytics
- Gear → Settings

**States:**
- **Active highlight** — current view indicator
- **Recording pulse** — animated dot when recording from a non-Transcribe view
- **Locked** — navigation disabled during active edit sessions

### Navigation Store

`frontend/src/lib/navigation.svelte.ts` manages navigation state using Svelte 5 runes:

| Property | Type | Purpose |
|----------|------|---------|
| `current` | `ViewId` | Active view |
| `pendingTranscriptId` | `number \| null` | Pre-select transcript for Refine/Edit |
| `pendingTranscriptMode` | `"view" \| "edit"` | How to open the pending transcript |
| `editReturnTarget` | `ViewId \| null` | Where to return after Edit completes |
| `isNavigationLocked` | `boolean` | Blocks navigation during edits |
| `appendTargetId` | `number \| null` | Transcript ID for continue-recording mode |

---

## Shared Components

### Layout & Structure

| Component | Purpose |
|-----------|---------|
| `IconRail.svelte` | Main navigation sidebar |
| `TitleBar.svelte` | Window title bar with recording indicator |
| `WorkspacePanel.svelte` | Transcript display container (standard, recording, minimal layouts) |
| `ActionBar.svelte` | Floating action bar (save/cancel/refine) |
| `EmptyState.svelte` | Blank state placeholder |

### Recording

| Component | Purpose |
|-----------|---------|
| `RecordingControls.svelte` | Mic button + pulse visualizer |
| `RecordingPulse.svelte` | Audio-reactive blob animation (10-point Catmull-Rom spline, 280ms retarget) |

### Input & Controls

| Component | Purpose |
|-----------|---------|
| `StyledButton.svelte` | Button with variant support (primary, secondary, danger) |
| `CustomSelect.svelte` | Dropdown with search, multi-select, templates |
| `ToggleSwitch.svelte` | Boolean toggle |
| `KeyBindCapture.svelte` | Hotkey capture modal |
| `Tooltip.svelte` | Hover tooltips |
| `TagBar.svelte` | Quick tag selection and management |

### Data Display

| Component | Purpose |
|-----------|---------|
| `StatCard.svelte` | KPI display card (icon, value, label, subtitle) |
| `DiffView.svelte` | Side-by-side diff highlighting |
| `MarkdownBody.svelte` | Markdown rendering for transcript text |
| `ActivityHeatmap.svelte` | Month-sectioned activity grid |

### Settings-Specific

| Component | Purpose |
|-----------|---------|
| `AsrModelCard.svelte` | Model selector with download button |
| `OutputCard.svelte` | Output format/behavior settings |
| `MaintenanceCard.svelte` | Health stats, clear data, export all |
| `DownloadButton.svelte` | File download with progress indicator |

### Feedback

| Component | Purpose |
|-----------|---------|
| `ToastContainer.svelte` | Toast notification system |

---

## Reactive Stores

### State Management Pattern

All reactive state uses **Svelte 5 runes** — no legacy stores or `writable()`/`readable()`.

| Store File | Purpose |
|------------|---------|
| `navigation.svelte.ts` | View routing, pending transcript, nav locking |
| `selection.svelte.ts` | Multi-select manager for bulk operations |
| `toast.svelte.ts` | Toast notification queue |

### Selection Manager

The `SelectionManager` (`selection.svelte.ts`) handles multi-select state for TranscriptsView:

- Toggle individual items
- Select all / deselect all
- Range selection
- Returns selected IDs for bulk operations

---

## API Communication

### REST Client

`frontend/src/lib/api.ts` provides typed fetch wrappers for all backend endpoints:

```typescript
export async function getTranscripts(params: TranscriptListParams): Promise<TranscriptListResponse>
export async function deleteTranscript(id: number): Promise<void>
export async function dispatchIntent(intent: Intent): Promise<void>
// ... etc
```

All API payloads have TypeScript interfaces. No `any` types.

### WebSocket

`frontend/src/lib/ws.ts` manages a persistent WebSocket connection:

- Auto-reconnect on disconnect
- Typed event discriminated union (`frontend/src/lib/events.ts`)
- Subscribe to specific event types with type-safe callbacks
- Events include: `transcription_complete`, `refinement_complete`, `recording_started`, `config_updated`, `download_progress`, `bulk_refinement_progress`, etc.

### Event Types

`frontend/src/lib/events.ts` defines a discriminated union of all server→client events with type guards:

```typescript
export const eventGuards = {
    transcription_complete: (data): data is TranscriptionCompleteData => ...,
    refinement_complete: (data): data is RefinementCompleteData => ...,
    // ...
}
```

---

## Utility Modules

| File | Purpose |
|------|---------|
| `formatters.ts` | Date, time, WPM, duration formatting |
| `textAnalysis.ts` | Word count, filler detection, Flesch-Kincaid grade |
| `exportUtils.ts` | Export format builders (CSV, JSON, TXT, Markdown) |

---

## See Also

- [Design System](Design-System) — CSS tokens and styling conventions
- [Architecture](Architecture) — Full system design
- Individual view pages for detailed documentation
