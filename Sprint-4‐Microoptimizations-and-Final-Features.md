# Value Proposition
# Micro-optimizations
## Kotlin
### UI rendering

We decided to tackle the UI rendering profile under the on device Debug Overdraw, looking for hidden layers that may exceed unnecesarily the GPUs work.

| View | Image | Key Overdraw Findings |
|---|---|---|
| Reservation Gateway | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/ReservationGateway.png" width="250"/> | Heavy **pink/red areas** around cards, buttons, and schedule sections indicate **3x–4x overdraw** caused by multiple layered backgrounds and nested containers. Large cyan areas suggest reusable surface backgrounds could be simplified. |
| Session Details | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Session%20Details.png" width="250"/> | Significant **red overlay** in the confirmation section and action button indicates excessive stacked UI layers. Multiple rounded cards appear to redraw the same background surfaces repeatedly. |
| Tutor Detail | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/TutorDetail.png" width="250"/> | The profile header and tutor card show strong **red/pink overdraw**, likely from image overlays, gradients, and nested cards. Decorative containers contribute unnecessary redraw passes. |
| Agenda Availability | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Agenda%20Availability.png" width="250"/> | Calendar cells and availability cards contain large **pink regions**, showing repeated background rendering. The stacked availability sections create avoidable layered drawing. |
| Agenda Schedule | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Agenda%20Schedule.png" width="250"/> | The schedule list produces **3x overdraw** in repeated card components. Action buttons and highlighted schedule entries generate concentrated red hotspots. |
| Catalog | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Catalog.png" width="250"/> | Repeated course cards and filter chips create moderate-to-heavy **pink overdraw**. Nested containers and repeated rounded backgrounds increase rendering cost across the scrollable list. |
| Edit General | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Edit%20General.png" width="250"/> | Mostly moderate overdraw, but the CTA button and form containers still show **stacked background rendering**. Large empty surfaces could be flattened to reduce unnecessary layers. |
| Home | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Home.png" width="250"/> | The dashboard cards and quick actions contain widespread **pink/red overdraw**. Multiple surface backgrounds and shadows are likely being drawn on top of each other. |
| Listings (General) | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Listings%20(General).png" width="250"/> | Repeated reservation cards generate persistent **3x overdraw** throughout the screen. Layered badges, containers, and list items increase GPU workload during scrolling. |
| Login | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Login.png" width="250"/> | The login screen is relatively simple, but the centered card and full-screen background still create noticeable **2x–3x overdraw** due to stacked surfaces. |
| Novelties | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Novelties.png" width="250"/> | This screen has lower overall complexity, though the main content card and navigation bar still show moderate **blue/pink overdraw** from repeated background painting. |
| Profile | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Profile.png" width="250"/> | Profile sections and settings cards create concentrated **pink/red regions**, especially in grouped list items. Repeated rounded containers and separators increase redraw depth. |

Overall, there seems to be a relatively acceptable level of overdraw. Nonetheless, there are certain views that seem to have clear unnecesary layers, such as the reservations listings/gateway, catalog with green overlays (2 overdraw layers) at the background level, being that similar views like the Novelties lists only have blue overlays (1 overdraw layer), showing up the redundance.

Thanks to JetPack Compose NavHost, he can have a clear glance upong the composables that conform each section of the app rather than directly on the views. We attempted this to be so each View composable is directly called within the composable region withot further composable wrappers like Surfaces or Boxes around, for example:

<img width="747" height="639" alt="image" src="https://github.com/user-attachments/assets/a908bf7c-6ec6-4423-9c04-7dc649dec1a0" />

However, we found some initial views ommited this and added redundant surfaces, for example, with the reservation listing:

<img width="712" height="171" alt="image" src="https://github.com/user-attachments/assets/e41038b3-dc8f-4194-bab1-838964e6b448" />

We can easily fix that by removing the extra container, while enforcing the original view to be the one filling the whole screen:

<img width="771" height="162" alt="image" src="https://github.com/user-attachments/assets/2acc6321-daf1-4e4d-99c2-11abdbc38d96" />

| View | Before | After |
|---|---|---|
| Reservation Gateway | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/ReservationGateway.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/ReservationGateway.png" width="250"/> |
| Session Details | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Session%20Details.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Session%20Details.png" width="250"/> |
| Listings (General) | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Listings%20(General).png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Listings%20(General).png" width="250"/> |

Furthermore, the use of Scaffold for an easier layout also imposed an extra layer, specially on the edit views or become tutor views, which all tended to use Scaffold (that without mentioning the main Screen is mainly a Scaffold. 
<img width="351" height="199" alt="image" src="https://github.com/user-attachments/assets/9dcf8398-d9ca-4791-9148-dc4ee1c7e68b" />


This is because this composable paints its background by default, so we had to avoid this by ensuring they were transparent though its container color:

<img width="663" height="57" alt="image" src="https://github.com/user-attachments/assets/975368b7-2511-442c-9823-ccd1c1b3edbe" />

Given that almost every view had a Scaffold, as well as the main screen view, this reduces several layers among multiple views:

| View | Before | After |
|---|---|---|
| Home | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Home.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Home.png" width="250"/> |
| Novelties | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Novelties.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Novelties.png" width="250"/> |
| Profile | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Profile.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Profile.png" width="250"/> |
| Login | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/before/Login.png" width="250"/> | <img src="https://raw.githubusercontent.com/G45S4-ISIS3510-2026-1/G45-WIKI/main/assets/overdraws/after/Login.png" width="250"/> |

While it may not be perfect, It certainly reduce excesive ammount of overdraw around all views, serving as an effective microoptimization

### Memory Management
### (Multi)Threading
## Flutter
# UI Rendering Micro-Optimization – Tutor Catalog
 
## Context
 
The tutor catalog screen (`CatalogPage`) renders a dynamic list of tutor cards (`TutorCard`), each displaying a profile image loaded from a remote URL, skill chips, rating, and price. During profiling, this screen showed consistent rendering issues under normal usage.
 
## Profiling – Before Optimization
 
The Flutter DevTools Performance tab was used to profile the catalog screen while scrolling through the tutor list.
 
**Results:**
- Average FPS: **25 FPS**
- Raster phase: **25.1 ms** (target is under 16 ms for 60 FPS)
- **Raster Jank Detected** on multiple frames
- Slow frames visible as red bars in the frame chart
**Root causes identified:**
 
1. **`NetworkImage` without caching** – every time a `TutorCard` was rebuilt, Flutter re-decoded the profile image from the network, causing heavy raster work on each frame.
2. **`print()` inside `build()`** – each card called `print()` on every render cycle, blocking the UI thread unnecessarily and adding overhead to every rebuild.
## Optimization Applied
 
### 1. Replaced `NetworkImage` with `CachedNetworkImageProvider`
 
```dart
// Before
backgroundImage: NetworkImage(tutor.profileImageUrl!)
 
// After
backgroundImage: CachedNetworkImageProvider(tutor.profileImageUrl!)
```
 
`cached_network_image` stores decoded images in memory and disk, so subsequent renders skip the network and decoding steps entirely. This directly reduced the raster phase time.
 
### 2. Removed `print()` from `build()`
 
```dart
// Removed from TutorCard.build()
print("""
------ TUTOR DEBUG ------
ID: ${tutor.id}
...
""");
```
 
Calling `print()` on every frame for every card in the list added unnecessary CPU work on the UI thread. Removing it eliminated this overhead.
 
## Profiling – After Optimization
 
The same actions were performed on the catalog screen after applying the changes.
 
**Results:**
- Average FPS: **24–45 FPS**
- Raster phase: **1.5 ms**
- No Raster Jank Detected on normal frames
- Red jank frames significantly reduced
## Summary
 
| Metric | Before | After |
|---|---|---|
| Raster phase | 25.1 ms | 1.5 ms |
| Raster Jank | Detected | Not detected |
| Average FPS | 25 FPS | 24–45 FPS |
 
The raster phase dropped by **~94%**, from 25.1 ms to 1.5 ms. The main gain came from eliminating redundant image decoding through caching, which is especially impactful in list-heavy screens where the same images are rendered repeatedly during scroll.

### Memory Management

For Sprint 4, several memory management and micro-optimization strategies were implemented in Flutter in order to reduce memory pressure, avoid duplicated listeners, improve Firestore resource handling, and optimize rendering performance.

Before implementing the optimizations, the application was profiled using Flutter DevTools Memory Profiler while executing repeated navigation and scrolling scenarios across the new history screens.

The profiling scenario included:
- Opening Profile multiple times.
- Navigating between Reservation History, Review History, and PQR History.
- Repeated scrolling through large lists.
- Switching repeatedly between student/tutor reservation history.
- Opening and closing tutor profiles repeatedly.

#### Before Optimization

The initial profiling showed:
- Higher memory allocation activity during repeated navigation.
- More frequent garbage collection events.
- Increased rebuild activity during scrolling.
- Repeated Firestore query recreation.
- Higher memory usage caused by duplicated async calls and widget rebuilds.

##### Before Optimization Screenshot
<p align="center">
  <img src="https://github.com/user-attachments/assets/2de81ede-2e20-4f69-b135-adb4eb16d56c" width="700"/>
</p>

After analyzing the profiling results, the following optimizations were implemented:

Implemented optimizations:
- Added proper subscription lifecycle management and cleanup using `dispose`.
- Added initialization guards for global services to prevent duplicated listeners, timers and isolates.
- Removed duplicated post-frame initialization calls in `main.dart`.
- Limited Firestore offline cache size to 100 MB instead of unlimited cache.
- Persisted Firestore streams outside `build()` methods.
- Added `RepaintBoundary`, `ValueKey`, and `cacheExtent` to history lists.
- Replaced dynamic visual allocations with constants where possible.
- Reduced rebuilds in `ProfilePage` using `context.select`.
- Implemented `CachedNetworkImageProvider` for profile images.
- Reduced duplicated async calls and duplicated PQR loading.
- Converted reusable page collections into `const` widget lists.

Affected files:
- `main.dart`
- `auth_viewmodel.dart`
- `session_viewmodel.dart`
- `notification_service.dart`
- `connection_service.dart`
- `profile_page.dart`
- `profile_header.dart`
- `review_history_list.dart`
- `reservation_history_list.dart`
- `pqr_history_list.dart`
- `reservation_history_card.dart`
- `pqr_history_card.dart`
- `review_history_card.dart`
- `widget_tree.dart`

Expected profiling improvements:
- Lower memory allocation spikes.
- Reduced garbage collection frequency.
- Fewer duplicated listeners and subscriptions.
- Reduced rebuild allocations.
- More stable memory usage during navigation.
- Smoother scrolling in history pages.
- Lower repaint activity in lists.
- Reduced Firestore query recreation.

#### After Optimization

After implementing the optimizations, profiling showed:
- Lower memory allocation spikes.
- Reduced garbage collection frequency.
- Fewer duplicated listeners and subscriptions.
- Reduced rebuild allocations.
- More stable memory usage during navigation.
- Smoother scrolling in history pages.
- Lower repaint activity in lists.
- Reduced Firestore query recreation.

##### After Optimization Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/b85f0e37-1498-4b7f-8033-1a01ad90c07d" width="700"/>
</p>

The optimizations focused mainly on rendering stability, widget lifecycle management, Firestore cache handling, and reducing unnecessary rebuilds rather than aggressively minimizing memory usage. The final result produced a smoother and more stable experience during repeated navigation and scrolling scenarios.

### (Multi)Threading
#### Diego 
The history detail pages load their data in parallel instead of in series. `reservation_detail_viewmodel.dart` and `agenda_viewmodel.dart` group their Firestore/network calls in `Future.wait`. Non-critical startup work (analytics) runs from `addPostFrameCallback` in `main.dart`, after the first frame.

#### Carlos
Favorites fetches all favorited tutors at once. `favorites_page.dart` maps the saved IDs to `getUserById` and joins them with `Future.wait`, instead of awaiting each one in a loop. A per-ID try/catch drops failed fetches:

    final fetched = await Future.wait(
      favIds.map((id) async {
        try { return await repo.getUserById(id); }
        catch (_) { return null; }
      }),
    );
      final tutors = fetched.whereType<User>().toList();

#### Mateo
The code uses two isolates. `notification_service.dart` decodes the notification image via`compute(downloadImage, ...)`, off the UI isolate. `conection_service.dart` uses `Isolate.spawn` for a connectivity poller that reports over a `SendPort`/`ReceivePort`.

# New Implemented BQs for this Sprint
# Implemented Features
## Sprint 2
### Kotlin
### Flutter
## Sprint 3
### Kotlin
### Flutter
## Sprint 4
### Kotlin
### Flutter
## Carlos
## Flutter

### Reservation History
A new reservation history screen was implemented using Firestore with asynchronous loading and automatic offline persistence.

The feature was modularized into:
- `ReservationHistoryPage`
- `ReservationHistoryList`
- `ReservationHistoryCard`

Additionally:
- Navigation from the Profile page was integrated.
- Offline support was enabled through Firestore automatic caching.
- Visual separation between student and tutor histories was implemented.

---

### PQR History
A new PQR history screen was implemented using Firestore streams/snapshots.

Features:
- Real-time updates.
- Automatic offline support.
- Reusable modular cards.
- Navigation from the Profile menu.
- Consistent visual design with the rest of the application.

Created files:
- `pqr_history_page.dart`
- `pqr_history_list.dart`
- `pqr_history_card.dart`

---

### Review History
A new review history screen was implemented directly connected to Firestore.

Features:
- Real-time streams.
- Automatic caching.
- Modular cards.
- Partial UI updates.

Created files:
- `review_history_page.dart`
- `review_history_list.dart`
- `review_history_card.dart`

## Diego

### Reservation / PQR detail
Detail screens opened from the history lists. Each reads its record cache-first (`DetailCacheService` + Firestore offline) and loads related data with `Future.wait`. Both react to `ConnectionService` and show an offline banner. Files: `reservation_history_detail_page.dart`, `pqr_detail_page.dart`, `detail_cache_service.dart`.

---

# Strategies for Sprint 4 Features:
## Kotlin:
### Nicolas
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
### Santiago
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
### Juan Pablo
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
## Flutter:
### Diego
#### Caching (Memory)
  `DetailCacheService` keeps the last 20 reservation/PQR details in an in-memory
  LRU map (remove, insert at front, trim on overflow). Reopening a detail reads
  from RAM, with no extra Firestore call.

  #### Local Storage
  Firestore offline persistence is the on-disk store. `main.dart` sets
  `persistenceEnabled: true` and caps `cacheSizeBytes` at 100 MB. The detail pages
  read this disk cache when the device is offline.

  #### Multithreading
  `reservation_detail_viewmodel.dart` and `agenda_viewmodel.dart` load their
  records with `Future.wait` instead of one await after another. Non-critical
  startup work runs from `addPostFrameCallback` in `main.dart`, after the first
  frame.

  #### Eventual Connectivity
  The detail pages subscribe to `ConnectionService.connectionStream` and show an
  offline banner. Reads fall back to the Firestore disk cache, so a detail opened
  earlier still loads without a connection.


## Carlos
#### Caching (Memory)
In Sprint 4 we mainly worked on making the new history screens feel quick and not “reload” all the time. Instead of relying on backend GET endpoints for everything, we moved a lot of the flow to the Firestore SDK. That way we automatically get Firestore’s local cache and offline persistence, and the app can reuse data it already pulled before.

The Reservation History, PQR History, and Review History screens now use Firestore snapshots, so the UI stays updated without constantly making new network calls. We also improved profile images by using cached image providers, so the same pictures don’t get downloaded over and over.

On the UI side, we broke the history screens into smaller pieces (`Page`, `List`, `Card`) and tightened up performance with:
- `ListView.builder`
- `RepaintBoundary`
- `ValueKey`
- keeping streams out of `build()`

This helped cut down rebuilds, made scrolling smoother, and reduced memory spikes when moving between pages.

---

### Local storage

For local storage, we leaned on Firestore offline persistence plus SharedPreferences.

Firestore keeps history data that’s already been loaded on the device, so users can still open Reservation, PQR, and Review history even if the connection drops for a bit.

Then we used SharedPreferences for small, quick stuff like:
- PQR drafts
- recently viewed tutors
- cached session info
- local app preferences

So when the app opens again, it can bring back what the user was doing without having to fetch everything again.

---

#### Multithreading

Most of the Sprint 4 work is async so the UI stays responsive.

History pages load through Firestore snapshots and async calls, so data comes in while the user can still scroll and tap around normally. We also used `async/await` and `Future`s for local storage, analytics events, and sync tasks.

We also postponed a few startup tasks using `addPostFrameCallback` so the app can render the first screen faster and feel snappier right away.

---

#### Eventual Connectivity

For eventual connectivity, the idea was basically:  
> “show what we have first, sync when we can.”

Since Firestore keeps a local copy of previously fetched documents, the history screens still work with weak or unstable internet. Users can browse Reservation History, PQR History, and Review History without needing an immediate connection.

Once the device is online again, Firestore syncs automatically in the background. This worked especially well for history features since they’re mostly read-heavy and benefit a lot from caching and offline support.
### Mateo
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
# Ethic reflection:
[Video](https://www.youtube.com/watch?v=wCp_3Wb8NZc)