# Heroes of the Table — Tactical Console / War Table

**A browser-based control interface for tabletop role-playing sessions.**

Heroes of the Table brings animated battle maps, session objectives, tactical annotations, and map bookmarks into a single GM-focused workspace. It is designed to support sessions around a physical gaming table or on a shared screen, without requiring players to install an application.

## Project identity

The app, browser tab, and both in-game themes use the **Heroes of the Table** name.
The GitHub repository and Pages URL use **Heroes-of-the-Table-GM-Console** to distinguish the GM tool from the video channel.
Modern remains **Tactical Console**; Fantasy remains **War Table**. The video channel and this map-management console now share one brand.

> Browser storage key names from earlier versions are intentionally retained for backwards compatibility.

## Two immersive interfaces

- **Tactical Console (Sci-Fi):** a cinematic command-table aesthetic with graphite surfaces, cyan-blue indicators, angular panels, and subtle CSS-only scanning animations.
- **War Table (Fantasy):** a scenic dark-parchment interface with aged bronze and gold detailing, ornamental framing, and a classic fantasy typographic hierarchy.

Both themes share the same controls and saved session data, while some interface labels adapt to their setting.

## Current branding: Heroes of the Table

- Page title, browser tab, social metadata and header wordmark now read **Heroes of the Table** in both themes.
- **Load File** replaces the old label for opening a local image or video, without changing file loading.
- Existing map bookmarks, session objectives, annotations, and preferences retain their original browser storage identifiers, so nothing needs to be migrated.

## Objective tabs and local data backups

The Objectives sidebar supports multiple independent named tabs (for example **Main Quest**, **Side Quests**, **Session 2**), each with its own progress meter, ordered missions/quests, and editable states. Use **+** to add tabs; rename, move left/right or delete the selected tab with the compact buttons beneath them. Deleting a tab requires confirmation. All existing objectives migrate automatically into the first tab without discarding the original legacy stored list.

**Export Data** downloads a JSON backup containing all application-owned browser localStorage data: objectives and tabs, favorites, per-map drawings, colored Letter Tokens and counters, settings and custom names. **Import Data** checks the backup format and confirms before replacing existing console data; after import the page reloads. Export before importing if you may want to keep current data. Backup and restore work entirely in your browser and need no user account or server. Original local video/image files are **not included** and must be selected again. Backups reflect each device's own data only.

The Fantasy map **Underdark Crystal Cavern** is present in the catalog with a release timestamp of January 3, 2027 at 12:00 Italy time. The app skips the entry until that timestamp and offers it on the next catalog load/reload, once YouTube has made the video public. The catalog contains 100 maps total (84 Modern and 16 Fantasy), counting this upcoming entry.

## Current map-tool interaction

The free-form color input has been replaced by a compact popover with **10 fixed, moderately saturated colors**: Red, Orange, Yellow, Green, Turquoise, Blue, Purple, Pink, White and Black. White is the default for new selections; the last selected color is saved per browser and reused for both freehand strokes and new shapes. Existing annotation colors remain unchanged. The palette uses the same controls in Modern, Fantasy and fullscreen.

The **Letter Tokens** button (Ⓐ) adds circular 48-unit tactical pieces with consecutive labels A–Z, AA, AB and so on. Every battlemap keeps its own sequence; removing a piece does not relabel the others, while **Clear Map** resets the next token to A. The existing ten-color palette sets token backgrounds and each letter automatically uses contrasting dark or light ink. Tokens use the normal tap-to-place, drag-to-resize, drag-to-move, erase, Undo/Redo and per-map local saving behavior. No outlines are added; only a subtle exterior shadow helps visibility.

The **Video** and **Move** buttons have been removed to keep the toolbar compact. Both in the normal view and fullscreen, the tools are visible by default but **no drawing tool is selected**: the embedded player is interactive. Selecting **Draw**, **Erase** or a geometric marker activates the annotation layer. A click on empty space places a marker, while dragging it enlarges the new marker. Dragging an existing marker moves it directly, without changing tools. **Hide Tools** clears the selected tool and immediately returns control to the video. **Show Tools** reveals the toolbar with no active tool, so the player remains interactive until the GM selects one. Undo/Redo and per-map annotation saving are unchanged. Geometric shapes have no dark outlines.

Embedded YouTube battle maps load with autoplay disabled, so the user starts playback with YouTube's native **Play** control. Looping remains enabled. Local video files retain their existing playback behavior.

## Version 2.6: load local videos and images

The **Load Battlemap** panel now offers both a YouTube URL and a **Load File** file picker. Locally selected **video** files (MP4/WebM are the recommended formats; MOV/OGG/M4V may work where browser codecs allow) load directly in the stage with native playback controls, muted autoplay, and seamless looping. Local **images** (PNG, JPG, WebP, GIF, AVIF or BMP where supported) fill the stage without cropping (`object-fit: contain`).

Files are opened using browser object URLs and remain **on the user's device**, never uploaded. The original annotation tools, fullscreen dock and both visual themes work with either source. Annotations are keyed separately for each local file using filename, size and modification date, so reopening the same file restores its browser-local annotations. The files themselves cannot be automatically restored after a page refresh: choose the file again to resume. The browser's existing YouTube saved-map catalog cannot bookmark local files (its Save button is disabled for local media), and existing saved YouTube maps and localStorage keys remain intact.

## Version 2.5: map tools inside fullscreen

Native fullscreen and iOS/Safari fallback fullscreen now include the **same shared map annotation toolbar**, initially expanded as a compact translucent bottom dock. All tool choices, marker colors and Undo/Redo history are identical in windowed/fullscreen modes because the original toolbar DOM is moved into the fullscreen stage and back on exit.

The top-right **Hide Tools / Show Tools** toggle sits beside the fullscreen exit button. After about 3 seconds of mouse inactivity, only the toggle softly disappears; the drawing toolbar remains open until the user deliberately hides it. Moving the mouse across the fullscreen view or its top edge makes the toggle appear again; touch also wakes it. While the toggle is asleep in Video mode only, a temporary transparent interaction surface captures the first pointer movement over YouTube's cross-origin iframe, then immediately disappears so the video player remains usable. Drawing and marker modes are never covered.

When hiding the toolbar, the active annotation tool is cleared so invisible drawing controls never block the embedded player. Showing the toolbar also starts with no tool selected. The dock supports horizontal scrolling on small screens; blue/cyan styling in Modern and gold/brown in Fantasy. Reduced-motion preferences are respected. Favorites, objectives, per-video annotations and storage formats are unchanged.

## Version 2.4: click the empty map to enter a YouTube link

Before any video has been loaded, the empty battlemap area is a pointer- and keyboard-accessible shortcut to the **Load Battlemap** URL field. Clicking or pressing Enter/Space focuses the field and selects its contents, smoothly scrolling it into view when off-screen. A brief blue (Modern) or gold (Fantasy) outline draws attention to the field. The shortcut disappears as soon as the video is loaded, without interfering with YouTube playback or annotations.

## Version 2.3: subtle motion and a cleaner interface

- **Objectives** opens/closes with a smooth desktop width transition or mobile vertical slide instead of disappearing abruptly.
- **Tools** starts expanded and now opens/closes in an animated drawer. The hidden controls cannot receive keyboard focus.
- The **Saved Maps / Load Battlemap** outer panel now has a subtle line traveling continuously around all four sides (top → right → bottom → left) rather than the old top-only scan. Cyan in Modern, warm gold in Fantasy.
- Decorative symbols beside the Heroes of the Table wordmark and in the Saved Maps, Modern, Fantasy and Load Battlemap labels have been removed. Category names and counts remain.
- Reduced-motion preference disables continuous border animation and drawer transitions, for accessibility. No stored missions, saved maps, drawing data or video settings were changed.

## Version 2.2.1: drawing touch-up after QA

An audit of the published app confirmed the two themes, 84/14 catalog grouping, map selection, objective editing, tool visibility, annotations, undo/redo and fullscreen. The Draw tool now renders a visible, erasable dot for a single tap instead of retaining an invisible zero-length stroke. The visual design and existing localStorage keys remain unchanged.

## Version 2.2: illustrated Fantasy background

The **Fantasy** theme now uses the user-approved antique world map artwork from `assets/fantasy-background.webp` (optimized for lightweight loading). The map is shown on the page, Objectives panel, control panel and map header, replacing the older procedural illustrated background. Contrast overlays preserve readability. The **Modern** theme is unchanged.

## Version 2.1: simplified themes and clearer controls

- The theme selector uses only **Modern** and **Fantasy** (the tactical console and war-table visuals remain).
- The map annotation tools are **expanded by default** on each page load and can be collapsed using **Hide Tools**.
- The **Saved Maps** panel features visually prominent, distinct **MODERN** and **FANTASY** category buttons with per-category counts, plus the active category beside the panel heading. The library tabs are independent of the selected visual theme.
- Existing saved video links, renamed entries and annotations continue to use their original browser storage keys.

## Map collections: Modern / Fantasy

**Saved Maps** has two compact tabs, **Modern** and **Fantasy**. The built-in catalog contains **84 Modern maps**, including Cyberpunk, Sci-Fi, interior, exterior and scrolling battle maps, and **15 Fantasy maps**. The selection is independent of the application's visual Sci-Fi/Fantasy theme and persists locally.

Map groups are stored as `group: "modern" | "fantasy"` in `maps.json`. Existing catalog favorites without this property are automatically classified by their video ID; manually saved future maps join whichever tab was active when saved. User-edited titles and removed favorites are preserved.

## Heroes of the Table channel map catalog

**99 Grid battle maps** from [Heroes of the Table](https://www.youtube.com/@Heroes_of_the_Table) are listed in the public `maps.json` catalog. The catalog excludes old No Grid variants and short promotional collection videos.

The web app fetches this file on page load and offers newly cataloged maps inside **Saved Maps**. This only appends IDs never previously offered to that browser. Existing local favorites and user-edited names are retained; removing a catalog map locally stays removed.

**Future updates:** Add a verified public YouTube video ID, readable title, and URL to `maps.json` in the repository. On the next page load after GitHub Pages publishes the update, that map appears in Saved Maps without re-seeding older entries. An alternative for a one-off map is to paste its YouTube URL into the app and click **Save**, which saves it for that browser only.

## Features

- **Animated battle maps:** YouTube links, standard player controls, looping, and a fullscreen map view.
- **Objectives:** editable titles, descriptions, status colors, progress tracking, and drag-and-drop ordering on desktop and touchscreen.
- **Tactical map tools:** freehand drawing, five geometric markers with direct drag-to-move and drag-to-resize interactions, eraser, undo/redo, and clear-map action.
- **Saved Maps:** bookmark and quickly recall favorite YouTube battle maps.
- **Flexible workspace:** resizable objectives panel, collapsible tools, and responsive layouts for desktop, tablet, and mobile.
- **Local persistence:** missions, sorting, bookmarks, map annotations, and theme preferences are stored automatically in the browser.

## Objective states

- **Available** — blue
- **In Progress** — amber
- **Completed** — green
- **Failed** — red

The UI displays English labels while maintaining compatibility with the status values stored by older versions.

## Architecture and data

The application is a standalone static site built with **HTML, CSS, and vanilla JavaScript**. It does not require an application server or user account.

Data is stored in browser `localStorage`, **not on GitHub**. It is tied to each browser and site origin: it does not automatically sync between devices, and deleting site data may remove saved content. The existing storage keys remain unchanged across the redesign.

## Deployment

Published using **GitHub Pages** from the `main` branch at the repository root.

[Open Heroes of the Table](https://santilofaro.github.io/Heroes-of-the-Table-GM-Console/)

## Project status

**Version 1.9.2 — visible Fantasy atlas on mobile and desktop.** War Table now displays an illustrated dark-parchment cartographic band immediately above the battlemap, with clearly visible coastlines, mountains, and compass rose. It uses inline SVG and remains visible even when the page background is covered by the player and objective cards. Sci-Fi layout is unchanged.

**Version 1.9.1 — fantasy map visibility fix.** The dark parchment and antique cartography now appear directly on the War Table's Objectives panel and map controls, instead of being hidden beneath opaque panels. Coastlines, mountain ranges and the compass rose have improved visibility on mobile and desktop.

**Version 1.9 — thematic environmental backgrounds.** Sci-Fi uses a faint holographic technical blueprint, while Fantasy uses a dark parchment-style antique map with coastlines, mountains, and compass details. The maps are embedded as lightweight SVG data within CSS, with no external image dependencies. All prior v1.8 interactions remain intact.

**Version 1.8 — cinematic UI microinteractions.** Sci-Fi now has lightweight CSS scanning lines, status LEDs, and subtle frame illumination. Fantasy adds soft gold focus, hover, and touch feedback. Objective status changes animate briefly, and mobile tool selections display contextual English explanations. All ambient motion honors the operating system's reduced-motion preference. YouTube embeds can be affected by third-party playback restrictions, including player error 153; successful video playback must be validated on the published HTTPS site.

---

*Personal project for tabletop RPG session management.*
