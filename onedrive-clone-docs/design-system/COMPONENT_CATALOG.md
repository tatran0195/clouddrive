# Component Catalog

All components live in `packages/@clouddrive/ui/src/`.  
Each exports a named React component + TypeScript types.

---

## Primitives

### Button

```
Variants:   filled | outline | subtle | ghost | link
Sizes:      xs | sm | md | lg
States:     default | hover | active | disabled | loading
Special:    icon-only (square), left-icon, right-icon
```

```tsx
<Button variant="filled" size="md" leftIcon={<IconUpload />}>
  Upload
</Button>
<Button variant="ghost" size="sm" loading>
  Saving...
</Button>
```

### IconButton
Single icon, square, all Button variants. Used in toolbars.

### Input / TextInput

```
States:    default | focus | error | disabled | readonly
Slots:     leftSection, rightSection (icons, badges)
```

### Checkbox, Radio, Switch (Toggle)
Matches OneDrive's selection controls.

### Badge / Chip

```
Variants:  filled | outline | dot
Colors:    brand | success | warning | error | gray
Sizes:     xs | sm | md
```

Used for: file type labels, share status, version markers.

### Spinner / Loader

```
Variants:  spin | dots | bar (upload progress)
Sizes:     xs | sm | md | lg
```

### Avatar

```
Variants:  image | initials | icon
Sizes:     xs (24) | sm (32) | md (40) | lg (48) | xl (64)
```

Used for: collaborator badges, People tab.

### Tooltip
Delay: 400ms. Max width: 240px. Arrow pointer.

### Kbd
Keyboard shortcut display.

---

## Layout

### AppShell

```
┌─────────────────────────────────────────────────┐
│  Topbar (height: 48px)                          │
├──────────┬──────────────────────────────────────┤
│          │                                       │
│ Sidebar  │   Content                             │
│ (240px)  │                                       │
│          │                                       │
└──────────┴──────────────────────────────────────┘
```

Props: `sidebarCollapsed`, `detailsPanelOpen`, `detailsPanelWidth`

### Sidebar

```
Structure:
  ┌──────────────────────────┐
  │ [Logo] CloudDrive        │
  ├──────────────────────────┤
  │ + New                    │ ← PrimaryAction button
  ├──────────────────────────┤
  │ 🏠 Home                  │
  │ 📁 My Files              │
  │ 🤝 Shared                │
  │ 🖼️  Photos               │
  │ ⭐ Favorites             │
  │ 👤 People                │
  ├──────────────────────────┤
  │ QUICK ACCESS             │
  │  📂 Project X            │
  │  📂 Invoices             │
  ├──────────────────────────┤
  │ [Storage meter]          │
  │ 2.3 GB / 5 GB            │
  └──────────────────────────┘
```

### Topbar

```
┌──────────────────────────────────────────────────────────┐
│ [≡ Collapse]  [Breadcrumb trail]   [SearchBar]  [Avatar] │
└──────────────────────────────────────────────────────────┘
```

### Breadcrumb
Truncates middle segments. Clickable. Separator: `/`

### StorageMeter
Horizontal bar with label. Colors: green → yellow → red as quota fills.

---

## File Display

### FileGrid

```
Modes:
  - grid    → 4–6 col responsive card grid
  - tiles   → larger card with preview thumbnail
  - list    → compact table rows
  - photo   → masonry for Photos tab

Sort bar: Name | Modified | Size | Type + Ascending/Descending toggle
```

### FileCard (Grid mode)

```
┌─────────────────┐
│   [Thumbnail /  │
│    File Icon]   │
│                 │
│  filename.pdf   │
│  Jan 15, 2.3MB  │
│  ●●● (shared)   │
└─────────────────┘
```

States: default | hover (shows checkbox) | selected | dragging

### FileRow (List mode)

```
[ ☐ ] [Icon] Name.ext     Modified      Size    Shared by   [···]
```

### FileTile (Tiles mode)
Like FileCard but 2 cols, shows more metadata.

### FolderColorBadge
Small color swatch shown on folder cards/rows.

### FileTypeIcon
Maps MIME type → colored icon. Uses custom SVG sprite.

```typescript
// Complete MIME → icon mapping
const mimeIconMap: Record<string, { icon: FC; color: string }> = {
  'application/pdf':                    { icon: IconFilePdf,   color: '--color-file-pdf' },
  'application/msword':                 { icon: IconFileWord,  color: '--color-file-word' },
  'application/vnd.ms-excel':           { icon: IconFileExcel, color: '--color-file-excel' },
  'application/vnd.ms-powerpoint':      { icon: IconFilePpt,   color: '--color-file-ppt' },
  'image/*':                            { icon: IconFileImage, color: '--color-file-image' },
  'video/*':                            { icon: IconFileVideo, color: '--color-file-video' },
  'audio/*':                            { icon: IconFileAudio, color: '--color-file-audio' },
  'application/zip':                    { icon: IconFileZip,   color: '--color-file-zip' },
  'text/plain':                         { icon: IconFileText,  color: '--color-file-generic' },
  'text/html':                          { icon: IconFileCode,  color: '--color-file-code' },
  // ... etc
}
```

### SelectionCheckbox
Appears on hover over cards/rows. Checked = item selected.

### BulkActionBar
Fixed bottom bar when items selected:

```
┌──────────────────────────────────────────────────────────────┐
│  3 items selected  ✕   [Download] [Share] [Move] [Delete]   │
└──────────────────────────────────────────────────────────────┘
```

### ContextMenu
Right-click menu with full file operation set.

```
Open / Preview
Open with...
──────────────
Share
Copy link
──────────────
Download
──────────────
Rename          (F2)
Move to...
Copy to...
Favorite / Unfavorite
Color (folder only)
──────────────
Version history
Details
──────────────
Delete          (Del)
```

### DropZone
Full-area drag-target with animated border + center indicator.

---

## Modals

### ShareModal

```
┌───────────────────────────────────────────┐
│  Share "Project Proposal.docx"         ✕ │
├───────────────────────────────────────────┤
│  [Email input] + [Permission dropdown]    │
│                              [Send]       │
├───────────────────────────────────────────┤
│  Copy link: [——————————————————] [Copy]   │
│  Link type: Anyone ▼   Expires: None ▼    │
├───────────────────────────────────────────┤
│  People with access                       │
│  ○ You (owner)                            │
│  ○ alice@example.com  Can edit  [✕]       │
└───────────────────────────────────────────┘
```

### RenameModal
Simple input with validation (invalid chars blocked).

### MoveModal / CopyModal
Folder tree picker with breadcrumb and search.

### NewFolderModal
Name input + optional color picker.

### DeleteConfirmModal
"Move to Recycle Bin" soft delete vs "Permanently delete" hard delete.

### VersionHistoryModal

```
Version 3  (current)  — Jan 15, 2025 2:34pm  You  2.3MB   [···]
Version 2             — Jan 10, 2025 11:20am  You  2.1MB   [Restore] [Download]
Version 1             — Jan 5, 2025  9:00am   You  2.0MB   [Restore] [Download]
```

### UploadConflictModal
Shown when uploading a file with a same name:
Options: Replace | Keep both | Skip

---

## Upload UI

### UploadQueue
Floating panel (bottom-right):

```
┌──────────────────────────────────┐
│  Uploading (3)             ▼  ✕ │
├──────────────────────────────────┤
│  ✓ report.pdf          2.3 MB    │
│  ↑ presentation.pptx   45%  ─── │
│  ◷ image.png           Queued   │
└──────────────────────────────────┘
```

### UploadProgressBar
Animated fill bar with percentage label.

---

## Preview

### PreviewPanel (right-side slide-out)
Quick preview without leaving the file list. Shows:
- Image preview (zoom controls)
- PDF first page
- Video player
- Text/code preview
- File metadata sidebar

### FullPreviewModal
Full-screen overlay:
- Image: pan, zoom, rotate controls
- PDF: page navigation, zoom
- Video: full player controls
- Audio: waveform + controls

---

## Search

### SearchBar
Global search, in Topbar. Triggers on type (300ms debounce).
Keyboard: `Ctrl+F` focus, `Esc` clear, `↑↓` navigate results.

### SearchResultList
Groups results by: Files | Folders | Shared with me

### SearchFilters
Sidebar panel: Type | Date range | Size range | Shared by | Location

---

## Notifications

### NotificationBell
Badge count in Topbar. Click opens NotificationCenter.

### NotificationCenter (Popover)

```
┌──────────────────────────────────┐
│  Notifications    Mark all read  │
├──────────────────────────────────┤
│  alice shared "Q4 Report.xlsx"   │
│  2 minutes ago                   │
├──────────────────────────────────┤
│  Upload complete: image.png      │
│  5 minutes ago                   │
└──────────────────────────────────┘
```

### Toast
Auto-dismiss, 4s default. Types: success | error | warning | info | loading → success.
Stack up to 3, collapse older.

---

## Activity Feed

### ActivityFeed
Timeline of activity events for a file/folder.

```
[Avatar] alice renamed this file        2 days ago
[Avatar] you uploaded version 2         Jan 15
[Avatar] bob viewed this file           Jan 14
[Avatar] you shared with alice@...      Jan 10
[Avatar] you created this file          Jan 5
```

---

## People Tab Components

### PersonCard
Shows a contact, files shared with them.

### SharedFilesGroup
Grouped file list under each person.

---

## Accessibility Notes

- All interactive elements: visible focus ring (`--color-border-focus`)
- `aria-label` required on icon-only buttons
- File grid supports keyboard navigation (arrows, Enter to open, Space to select)
- Context menu opens with `Space` or `Ctrl+Click`
- Modal focus trap via `focus-trap-react`
- Reduced motion: all transitions respect `prefers-reduced-motion`
