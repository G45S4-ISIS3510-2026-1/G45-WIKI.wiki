# Value Proposition

# Value Proposition

Our tutoring platform delivers a seamless, intelligent, and resilient academic support experience by connecting students with qualified tutors through a modern cross-platform ecosystem built in Kotlin and Flutter.

The application is designed not only to facilitate tutoring session scheduling, but also to optimize the complete tutoring lifecycle through personalization, real-time communication, offline resilience, and performance-oriented engineering practices.

## Core Value Delivered

- **Efficient Tutor Discovery:**  
  Students can quickly discover tutors based on skills, faculty, ratings, pricing, and personalized recommendations generated from recent searches and similarity analysis.

- **Reliable Session Management:**  
  The platform provides an integrated reservation system with real-time availability, agenda visualization, QR-based session confirmation, session history, and responsive notifications for upcoming or modified tutoring sessions.

- **Personalized Academic Experience:**  
  Features such as favorite tutors, smart recommendations, review systems, and tutoring history allow students to build long-term academic relationships tailored to their learning needs.

- **High Availability and Offline Resilience:**  
  Through Firestore offline persistence, local caching strategies, draft persistence, and eventual connectivity handling, the application remains functional even under unstable network conditions.

- **Performance-Driven User Experience:**  
  The platform incorporates micro-optimization strategies including UI overdraw reduction, cached image rendering, coroutine-based concurrency, isolate usage, optimized threading, and memory-efficient rendering techniques to ensure responsive interactions and smooth navigation.

- **Cross-Platform Consistency:**  
  Both Kotlin and Flutter implementations follow modern architectural patterns (MVVM, repository pattern, reactive flows, asynchronous rendering) to guarantee maintainability, scalability, and consistent user experience across platforms.

- **Real-Time Interaction and Notifications:**  
  Users receive contextual notifications regarding tutor updates, reviews, session modifications, and academic events, supported by Firebase Cloud Messaging and Firestore reactive listeners.

- **Scalable and Data-Driven Architecture:**  
  The platform continuously collects analytics and business metrics to evaluate user behavior, optimize platform decisions, identify underutilized skills, and improve operational efficiency for both tutors and students.

## Strategic Differentiators

- Smart tutor recommendation engine based on similarity vectors and recent interactions.
- QR-based tutoring session verification system.
- Dynamic light/dark theme adaptation based on environmental brightness.
- Real-time novelty and notification center with unread state tracking.
- Persistent offline-first histories for reservations, reviews, and PQR flows.
- Performance profiling and optimization integrated directly into the development lifecycle.

## Business Impact

The platform reduces friction in academic tutoring coordination while improving trust, accessibility, responsiveness, and operational scalability. By combining intelligent recommendations, real-time synchronization, and robust mobile performance optimization, the application creates a tutoring ecosystem capable of supporting sustained student engagement and scalable educational support services.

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


### Memory Management

Objective
This section evaluates the app from a memory-management perspective, focusing on RAM stability after repeated navigation, heavy-screen loading, and back-navigation to Home. The goal is to identify whether the app behaves like a catastrophic leak, a transient retention pattern, or a normal burst-and-recovery mobile workload.

Profiling Setup
Tool: Android Studio Memory Profiler
Build: debug
Device: physical Android device
Method:
first run used as warm-up,
second run used as the reference capture,
memory was observed at stable start-up and after several queries plus loading a heavy screen and returning to Home.
Real Captures Used
Two real captures were used as evidence:

<img width="921" height="494" alt="image" src="https://github.com/user-attachments/assets/ddbfff5d-4725-416b-8490-8d00cd910d62" />


<img width="921" height="491" alt="image" src="https://github.com/user-attachments/assets/b8a3d751-e715-4648-a12f-5704ac515200" />


Baseline capture after opening the app

Total RAM: approximately 332.5 MB
Java heap: approximately 23.2 MB
Native memory: approximately 83 MB
Graphics: approximately 38.6 MB
Post-navigation capture after several queries, opening a heavy screen, and returning to Home

Total RAM: approximately 521.4 MB
Java heap: approximately 39.1 MB
Native memory: approximately 214 MB
Graphics: approximately 75.9 MB
Interpretation of the Captures
The most important observation is that the strongest growth occurs in Native and Graphics memory, not in Java/Kotlin heap alone.

This suggests that the app is not primarily suffering from a classic Java leak. Instead, the dominant pressure is more consistent with:

image and bitmap retention,
graphical resources associated with Compose rendering,
state retained across navigation,
and screen stacks that remain alive longer than expected.
The second capture also shows that memory does not immediately return close to the initial baseline after returning to Home. This does not prove a catastrophic leak, but it does indicate a retention plateau: memory remains elevated longer than ideal after leaving a heavy screen.

Code-Level Findings
The source code shows two likely contributors to this behavior:

1. Navigation stack growth
In MainScreen.kt, the bottom navigation was previously using direct navigation calls:

navController.navigate(it.label)
This pattern may create multiple instances of the same destination in the back stack, especially after repeated tab switching. In practice, this can retain:

previous composable trees,
previous ViewModel instances,
LazyListState,
collectors,
and Firestore listeners indirectly tied to destinations.
2. Multiple in-memory caches without trim strategy
The app already uses several useful caches:

TutorRepository.kt
ReservationDetailCacheManager.kt
ReviewLruCache.kt
These caches are positive for responsiveness, but before optimization they did not react to Android memory-pressure callbacks. In long sessions, this can preserve more memory than necessary when the system is already under pressure.

Memory Behavior Assessment
Based on the captures and the code review, the app currently behaves as follows:

It does not show immediate evidence of an irreversible Java heap leak.
It does show a meaningful increase in native/graphics memory after heavy navigation.
It likely retains screen and cache state longer than ideal after returning to lightweight destinations.
Therefore, the current behavior is better classified as:

temporary retention under navigation and image-heavy load, with insufficient recovery after back-navigation

Implemented Micro-optimizations
Two low-risk micro-optimizations were implemented.

1. Bottom-navigation memory optimization
The bottom navigation was updated to use:

launchSingleTop = true
restoreState = true
popUpTo(findStartDestination()) { saveState = true }
Expected effect:

avoids piling multiple copies of the same tab,
reduces unnecessary retained destinations,
improves memory recovery after repeated navigation loops.
2. Memory-pressure-aware cache trimming
A new MemoryPressureManager was added and wired into:

MainActivity.onTrimMemory()
MainActivity.onLowMemory()
When Android signals pressure, the app now:

trims caches under moderate pressure,
clears caches under stronger pressure.
This strategy was connected to:

TutorRepository
ReservationDetailCacheManager
ReviewLruCache
Expected effect:

lower retained working set during long sessions,
better survivability on lower-memory devices,
fewer late-session spikes after screen changes.
Expected Post-optimization Trend
The following chart is illustrative and represents the expected direction after the optimizations above. It is not a profiler screenshot and should not be presented as raw measurement evidence.

Illustrative memory trend

Before optimization:
Start baseline        ~332 MB
Heavy navigation      ~521 MB
Return to Home        high retention plateau

Expected after optimization:
Start baseline        ~332 MB
Heavy navigation      lower peak than before
Return to Home        faster drop toward steady state
Illustrative comparison

Scenario                     Before            Expected after
Baseline open                332.5 MB          ~similar baseline
Heavy screen + back          521.4 MB          lower retained total
Recovery after return        slow plateau      faster stabilization
Native/Graphics share        high              reduced relative pressure
Strengths
The app already uses bounded LRU caches instead of unbounded collections.
The review-detail screen uses cache-based navigation instead of redundant network fetches.
Firestore listeners are built with callbackFlow and awaitClose, which is safer than unmanaged listeners.
Weaknesses
The app is image-heavy, especially in tutor and home flows.
Bottom navigation originally allowed unnecessary destination stacking.
Caches existed, but without aggressive release under memory pressure.
Conclusion
The memory profile suggests that the app’s main risk is not a catastrophic JVM leak, but rather retained UI/native/graphics state after heavy navigation. The implemented optimizations target exactly that problem while keeping the architecture stable and avoiding risky refactors.

The recommended next step is to re-run the same profiler experiment and compare:

total RAM peak,
recovery after returning to Home,
and the relative growth of Native and Graphics memory.


### (Multi)Threading
<img width="1848" height="981" alt="Captura de pantalla de 2026-05-23 03-44-34" src="https://github.com/user-attachments/assets/c5207b8d-66b0-45fc-bda7-b707fe53389a" />

#### 1. Analysis Methodology
The trace was recorded with Simpleperf using two simultaneous events:
**cpu-clock** (CPU cycle samples every ~10 ms) and **sched:sched_switch**
(kernel-level thread context switches). The binary was inspected with `strings`
to extract method symbols present in sampled call stacks. Each appearance of a
symbol means that method was **actively executing on the CPU** during a sample.
A baseline was established: most ViewModels appear **2 times** in the symbol
set (e.g. `AgendaViewModel.`, `HomeViewModel.`). Symbols exceeding
that baseline were flagged as anomalies.
| Symbol | CPU samples | Interpretation |
|--------|-------------|----------------|
| `AgendaViewModel.` | 2× | Normal baseline |
| `HomeViewModel.` | 2× | Normal baseline |
| `PqrListViewModel.` | **6×** | n 3× above baseline |
| `TutorViewModel.` | **6×** | n 3× above baseline |
| `PqrViewModelFactory.create` | **6×** | n 3× above baseline |
| `listenToUserSessions$1.invoke` | **4×** | n concurrent with 2 others |
| `listenToReviews$1.invoke` | **4×** | n concurrent with 2 others |
| `listenToUnreadNovelties$1.invoke` | **4×** | n concurrent with 2 others |
| `flatMapLatest$1.invoke` (ReviewListVM) | **4×** | n 2 restarts per reload |
---
#### 2. Finding 1 — Concurrent Fetches from ViewModel Recreation
> **Profiling evidence:** `PqrListViewModel.` → **6 CPU samples** (3× the
> 2-sample baseline). `PqrViewModelFactory.create` → **6 CPU samples**.
### Diagnosis
`PqrListViewModel` appears 6 times in the trace, indicating it was constructed
at least 3 times during the session. Each construction fires `fetchPqrs()` in
`init {}`. Without a cancellation guard, if the previous ViewModel was not
destroyed before a new one started, **both fetches run concurrently**: two
parallel Firestore reads for the same data, with two `_uiState` updates arriving
in non-deterministic order.
### Fix — `PqrListViewModel.kt`
```kotlin
// Before
fun fetchPqrs() {
val userId = AuthHolder.authRepo.getCurrentUserId() ?: return
viewModelScope.launch {
_uiState.update { it.copy(isLoading = true) }
// Firestore fetch...
}
}
// After
private var fetchJob: Job? = null
fun fetchPqrs() {
val userId = AuthHolder.authRepo.getCurrentUserId() ?: return
fetchJob?.cancel() // cancel in-flight fetch
fetchJob = viewModelScope.launch {
_uiState.update { it.copy(isLoading = true) }
// Firestore fetch...
}
}
```
**Effect:** Eliminates the race condition where two Firestore calls update
`_uiState` in non-deterministic order.
---
#### 3. Finding 2 — Double-Emit Causing Redundant flatMapLatest Restarts
> **Profiling evidence:** `ReviewListViewModel$listenReviews$1$invokeSuspend`
> `$$inlined$flatMapLatest$1.invoke` → **4 CPU samples**. Each invocation
> cancels and relaunches an inner coroutine.
### Diagnosis
`reLoadReviews()` forced a re-emission by assigning `null` then the original
value back to `_dayFilter`. This produces **two distinct emissions** from
`combine()`, each restarting the `flatMapLatest` inner coroutine — the first
is cancelled mid-execution and discarded. With 2 reload events during the
session, the lambda appears **4 times** instead of the expected 2.
### Fix — `ReviewListViewModel.kt`
```kotlin
// Before
fun reLoadReviews() {
_uiState.update { it.copy(error = "") }
val current = _dayFilter.value
_dayFilter.value = null // emit 1 → restarts flatMapLatest
_dayFilter.value = current // emit 2 → restarts flatMapLatest
}
// After
private val _refreshTrigger = MutableSharedFlow(extraBufferCapacity = 1)
fun reLoadReviews() {
_uiState.update { it.copy(error = "") }
_refreshTrigger.tryEmit(Unit) // exactly 1 emit
}
// In listenReviews():
combine(
_isTutor, _dayFilter,
_refreshTrigger.onStart { emit(Unit) }
) { t, d, _ -> Pair(t, d) }
.flatMapLatest { ... }
```
**Effect:** Each `reLoadReviews()` call triggers exactly **one** flatMapLatest
invocation instead of two. Cancelled mid-flight coroutines are eliminated.
---
## 4. Finding 3 — Three Firestore Listeners Executing Simultaneously
> **Profiling evidence:** Three Firestore callback lambdas appear at the same
> frequency (**4× each**) within the same trace window.
### Diagnosis
All three listeners are `callbackFlow` implementations. The Firestore SDK
dispatches snapshots on its own thread pool. When all three receive an update
simultaneously (e.g. initial snapshot on session start), their callbacks run
in parallel. The default `callbackFlow` buffer is `Channel.BUFFERED` (64 slots),
so if Firestore sends rapid snapshots while the collector is busy, they
**accumulate in the buffer** and each triggers a redundant `_uiState` update.
### Fix — `ReservationsFireStoreManager.kt`, `ProfileListsFireStoreManager.kt`,
`NoveltyFirestoreManager.kt`
```kotlin
// Before
fun listenToUserSessions(...): Flow> = callbackFlow {
// query + addSnapshotListener...
awaitClose { registration.remove() }
}
// After
fun listenToUserSessions(...): Flow> = callbackFlow {
// query + addSnapshotListener...
awaitClose { registration.remove() }
}.conflate() // only latest snapshot delivered when collector is busy
```
**Effect:** Intermediate Firestore snapshots are discarded when the collector
is busy. The final state is always correct (most recent snapshot) with fewer
CPU cycles and fewer redundant `_uiState` updates.
---
#### 5. Change Summary
| # | Finding | Trace symbol | Samples | Modified file |
|---|---------|--------------|---------|---------------|
| 1 | Concurrent fetches from ViewModel recreation | `PqrListViewModel.` 6×, `PqrViewModelFactory.create` 6× | 6× | `PqrListViewModel.kt` |
| 2 | Double-emit causing redundant `flatMapLatest` restarts | `listenReviews$flatMapLatest$1.invoke` 4× | 4× | `ReviewListViewModel.kt` |
| 3 | 3 simultaneous Firestore listeners with buffered channel | `listenToUserSessions$1`, `listenToReviews$1`, `listenToUnreadNovelties$1` (4× each) | 4× each | `ReservationsFireStoreManager.kt`, `ProfileListsFireStoreManager.kt`, `NoveltyFirestoreManager.kt` |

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

# New Implemented BQs for this Sprint:
- **T3:** How frequently do users review reservation history compared to agenda views, and are there opportunities to reduce redundancy or prioritize one interface over the other?

- **T3/T4:** Which skills have been the least requested over the past year, and should efforts in those areas be reduced or removed from the platform’s skill catalog?

- **T3:** How much time does a user spend on average submitting a PQR (Petitions, Complaints, and Claims) request, and does its usage justify further optimization efforts?

- **T2:** How can users be notified when tutors marked as favorites modify their availability schedules?

- **T2:** How can users be notified when they receive a new review, including information about when their last tutoring session with that reviewer took place?

- **T1:** What is the average application startup latency during examination periods, and how does platform performance behave under peak demand conditions?
# Implemented Features
## Sprint 2
### Bussines features

- View details of tutoring sessions
- List tutors based on certain criteria (skills)
- Make reservation for a tutoring
- View tutor profile

### Requested features

- Recomendations of tutor by recent searchs
- Open the camera for the QR lecture (CAS feature)
- Login with microsoft (Authentication)
- Notification for upcoming session
- Limitation by hour
## Sprint 3

# 2. Features Implementes (SPRINT 2 + SPRINT 3)
## 2.1 Flutter
---

### Carlos (c.vargas)

### 1. PQR Flow

Users can submit **PQRS** (Petitions, Complaints, Claims, Suggestions) straight from the app.

* **Dynamic Form:** A dropdown sets the request type. The user writes a short description and, if it applies, links it to a tutoring session.
* **Validation:** The submit button won’t go through with empty fields or invalid input. The UI shows the issue right away.
* **Async Submission:** Requests are sent with `async/await` through `PqrRepository`, so the screen stays responsive.
* **Connectivity Handling:** `ConnectionService` blocks submission when there’s no connection. This avoids sending half-baked requests or ending up with mismatched states.

---

### 2. PQR List (User History)

Shows the user what they’ve already submitted, without making the screen feel “stuck” while loading.

* **Async Data Loading:** Uses `FutureBuilder` so the UI reacts cleanly to loading / success / error states.
* **Backend Integration:** Pulls the list from `GET /pqrs/by-author`.
* **Cache Fallback:** If the request fails, the app loads whatever is available in local storage instead of showing an empty screen.
* **User Experience:** Includes a loader, handles errors gracefully, and still lets the user continue using the app.

---

### 3. Tutor Reviews System

Students can leave feedback on tutors and see what others have said.

* **Reviews Display:** Reviews render inside the tutor profile via `TutorReviewsSection`.
* **Review Creation:** A modal collects:

  * Rating (numeric)
  * Text description
* **Backend Validation:** The backend prevents multiple reviews from the same user for the same tutor (keeps ratings from being spammed).
* **Connectivity Control:** When offline, submission is blocked to prevent “ghost reviews” that never reach the server.

---

### 4. Favorites System

Lets users mark tutors they like and find them again quickly.

* **Persistent Storage:** Stored locally with `SharedPreferences`.
* **Sync Strategy:** Favorites are associated with the current user so they can be restored reliably across sessions.
* **UI Integration:** The favorite toggle is available directly on tutor views (no extra screen needed).

---

### 5. Reviews & PQR Integration with Backend

Wires the features into backend endpoints using a repository pattern to keep networking code in one place.

* **Repositories Pattern:**

  * `PqrRepository` for PQRS requests
  * `ReviewRepository` for reviews
  * `UserRepository` for user-related reads/writes
* **Error Handling:** Validates status codes and uses defensive parsing to avoid crashes on unexpected responses.
* **Resilience:** When the backend fails, the UI falls back where possible instead of hard-stopping the user.

---

### 6. UI Interaction & UX Improvements

Small changes that make the flows feel faster and less frustrating.

* **Snackbars:** Quick success/error feedback (no guessing if something worked).
* **Loading Indicators:** Shown during async calls so users know the app didn’t freeze.
* **Form Persistence:** PQRS drafts aren’t lost during rebuilds/navigation.
* **Navigation Integration:** Moving between tutor profile and reviews is smooth and predictable.

---



### Mateo (a.jurado) - Flujo para volverse tutor

## Full Flow Implementation for Allowing a Student User to Become a Tutor

### **BecomeTutor Screen**
- Career selector with autocomplete  
- Skill selector filtered by career (dropdown connected to the backend)  
- Weekly availability selector with day and time, converted to ISO 8601 for the backend  
- Session price input  
- Form validations with user-facing error messages  

### **MVVM Architecture**
- `BecomeTutorViewModel` manages all form state  
- `UserRepository` performs three sequential backend calls:  
  1. Activate tutor mode  
  2. Update skills  
  3. Update availability  
- The view reacts to the ViewModel’s state through `Provider`  

## 2.2 Kotlin
### Juan Pablo (j.jerezz)
### 1. Become a Tutor Flow

This is a multi-step registration process that allows students to offer their services as tutors.

- **Step-by-Step Configuration:** Users select their Faculty (Major), specific Skills, set their Hourly Price, and define their Weekly Availability.

- **Offline Drafts:** Powered by `BecomeTutorDraftManager`, the app automatically saves progress to local storage. If the user closes the app or loses connection, they can resume exactly where they left off.

- **Resilient Publishing:** The `publishProfile` function orchestrates several sequential API calls (updating major, skills, schedule, and price) using `Dispatchers.IO` to ensure the UI never freezes during the process.

<img width="376" height="719" alt="Captura de pantalla de 2026-04-25 00-27-46" src="https://github.com/user-attachments/assets/f939cdd7-b0e7-41a2-9da2-565414bd9d62" />

<img width="376" height="713" alt="Captura de pantalla de 2026-04-25 00-29-33" src="https://github.com/user-attachments/assets/f02ca09d-016c-4164-b7d6-964a01e0016c" />

<img width="376" height="726" alt="Captura de pantalla de 2026-04-25 00-30-18" src="https://github.com/user-attachments/assets/02eb18ec-6a64-4970-8351-7935546a695c" />

---

### 2. Tutor Catalog (List)

The catalog provides a high-performance searchable list of all available tutors.

- **Smart Filtering:** Users can filter tutors by faculty (e.g., Engineering, Arts, Sciences) or search for specific names/subjects.

- **Optimized Sorting:** Supports ordering tutors by "Best Rating" or "Lowest Price." These operations run on `Dispatchers.Default` to handle large lists without impacting UI fluidity.

- **Pagination:** To save data and improve loading speeds, the list loads tutors in chunks (e.g., 10 at a time) as the user scrolls.

<img width="376" height="746" alt="Captura de pantalla de 2026-04-25 00-31-55" src="https://github.com/user-attachments/assets/a250846c-1909-41ae-aaec-334226f5edfc" />

---

### 3. Tutor Details & Reviews

This feature provides a deep dive into a tutor's profile and social proof.

- **Detailed Profile:** Loads comprehensive information, including the tutor’s specialized skills and full schedule, utilizing a caching system (`LruCache`) to avoid unnecessary data usage.

- **Review Creation:** Students who have completed a session can leave a rating and a comment. The system includes validation logic to ensure only eligible students can post reviews and prevents duplicate entries.

- **Formatted Feedback:** Reviews are automatically formatted and displayed chronologically to help students make informed decisions.

<img width="364" height="717" alt="Captura de pantalla de 2026-04-25 00-34-38" src="https://github.com/user-attachments/assets/e3a958c4-5f26-4a2b-a86f-2f9c32348425" />

<img width="366" height="724" alt="Captura de pantalla de 2026-04-25 00-35-15" src="https://github.com/user-attachments/assets/30860ac9-a034-44dc-a069-17d1f3a0d66e" />

<img width="379" height="746" alt="Captura de pantalla de 2026-04-25 00-35-53" src="https://github.com/user-attachments/assets/1535e72d-1659-465f-b7a0-84121ab6ad9d" />

---

### 4. Favorite Tutors

A personalized management system for students to keep track of their preferred tutors.

- **Optimistic UI:** When a user toggles the "Favorite" star, the UI updates instantly. If the background synchronization with the server fails, the app performs an automatic rollback to the previous state to maintain data integrity.

- **Global Sync:** Favorites are linked to the user's account, ensuring they are available across different devices once the user logs in.

<img width="375" height="616" alt="Captura de pantalla de 2026-04-25 00-32-57" src="https://github.com/user-attachments/assets/327887a5-f694-44c4-844d-49c844c7be53" />

<img width="375" height="741" alt="Captura de pantalla de 2026-04-25 00-33-29" src="https://github.com/user-attachments/assets/d906f29d-447f-43e1-b610-ed7bc24ffda0" />

### Nicolas:

#### * Reservation Gateway:
In order to allow users to scheduled tutoring sessions, I implemented a gateway through which, given the current available week (no sessions scheduled the same day nore on sundays), the tutors availability filtered from the backend, and the skills he/she offeres, scheduled a new session.

<img width="373" height="817" alt="image" src="https://github.com/user-attachments/assets/4f04cf39-2f38-4100-b369-ac4cb151592a" />

#### * Reservation Summary/QR confirmation:
Furthermore, in case you were to check on the details of said session, I implemented a detailed view of the current status, date, and participants of the session. In case the session is pending (has not been cancelled nor confirmed, and the waiting time after the scheduled date has not past (2 hours)), the users can confirm they meet through a QR verification code. Said code is given to the tutor, while the user has the option tu scan it. Furthermore, the user can check on previous sessions filtering by days since the presented them, upto 30 days or more (all of them)

<img width="369" height="777" alt="image" src="https://github.com/user-attachments/assets/da634578-fd93-42f6-9b0c-42572a7cd1c2" />
<img width="373" height="620" alt="image" src="https://github.com/user-attachments/assets/21aa00d6-bbfa-49ef-83e1-228141875c58" />

Additionally, I implemented a banner within the home page to advertise the user about his/her upcoming sessions, delivering lively the time pending to said sessions:

<img width="373" height="486" alt="image" src="https://github.com/user-attachments/assets/f148e409-e5d2-46f8-94ce-5ddf906d939a" />


#### * Smart feature/Tutor Recommendation:

Along a search engine, we implemented an smart feature that, based on the recent searchs (detail tutors visited), recommends the users/tutors with the most similar profiles, based on a CounterVectorMatriz and the vectorized information of said tutors (find the closes cosine-distanced vectors without including the same searched tutors)

<img width="349" height="257" alt="image" src="https://github.com/user-attachments/assets/ea43b7cc-7737-433e-9f95-c6a963915f90" />

#### * Novelties/Notifications:

Included previously push notification, but to ensure messaged were not lost after clicking on said notifications, we added a novelties views that serves a similar purpose, allowing to lively check on varied events as changes in tutor prices, sessions incoming, canceled/confirmed sesssions, etc. They are implemented througha global and view/limited firestore-sourced flow, which allow us to lively see the current number of unmarked novelties the user has received, marking them un the icon of the navigation dashboard, as well as filtering them by time received through firestore queries (also used for sessions).

<img width="370" height="632" alt="image" src="https://github.com/user-attachments/assets/de40f658-a93d-4b86-bce0-8a4b4e854ef0" />
<img width="530" height="111" alt="image" src="https://github.com/user-attachments/assets/c98575d8-fb80-40af-8197-6313092003bd" />


#### * CA Feature/ LiveTheme:
Using another kotlin flow and listener tied to a handlerthread, the app is constantly checking on light variation in the environment, in such way that if the surrounding is too bright, we switch to the light theme, while when it is too dark, it switches to the dark theme. The dynamic theme is options and can be replaced for the device-defined theme, unregistering the listener and closing the thread.

<img width="369" height="688" alt="image" src="https://github.com/user-attachments/assets/a2fe154e-acf9-4cbc-a8b1-6d467f579778" />
<img width="367" height="664" alt="image" src="https://github.com/user-attachments/assets/da9aabf8-c1ed-4ad6-98a7-4051897ce995" />



## Sprint 4
### Kotlin
  #### PQR Creation Form -Juan Pablo                                                                                                                                                                                                      
  - New screen (`PqrScreen`) that lets users submit a Petición, Queja, or Reclamo.                                                                                                                                             
  - Dropdown selectors for report type and reason/topic; free-text description field.                                                                                                                                          
  - Optional session linking: users can attach a past tutoring session to the report. Each session item shows the tutor's profile photo.                                                                                       
  - Only concluded or cancelled sessions are shown in the picker — pending sessions are excluded because the backend rejects PQRs filed against sessions that have not yet taken place.                                        
  - Submit button is automatically disabled when the device is offline, with a contextual error message.                                                                                                                       
  - Draft persistence via `PqrDraftManager`: the form state survives navigation and process death, and is cleared on successful submission.
  #### Responsive Notifications-Nicolas
  - Implemented a custom FCM service, allowing the app to receive notification even while open, while also responding to the notifications content
  - Notifications regarding a upcoming or modified sessions will guide the user to the session detail upon app launch
  - Notifications regarding a upcoming or modified aspect of a tutor will guide the user to the tutor profile upon app launch
  #### Agenda Section-Nicolas
  -User can now scatter around dates for previous precise sessions, either through a week banner or choosing an specifc date through the calendar option.
 - Furthermore, tutors can also check the availability currently used, displaying slots from 7 to 20.
 #### Price and Availability Update:
- Recycling the become tutor flow, this sections allow an already stablished tutor to update either the price per session/hour or the time slots to offer tutoring sessions monday through saturday.



<img width="345" height="652" alt="image" src="https://github.com/user-attachments/assets/49a593f0-cee8-4ac2-bd9f-337199ce5288" />

<img width="341" height="628" alt="image" src="https://github.com/user-attachments/assets/66b69044-58cb-486f-ba61-0f0806fd33ab" />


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
#### Caching (Memory):

The strategies for this sprint were limited to image bitmaps through the specialized library Coil. Specifically, to render images of the corresponding peer (tutor or student) the notification came from.

<img width="691" height="236" alt="image" src="https://github.com/user-attachments/assets/23bdb84a-dd81-4ffa-a4d3-9fe727efbc69" />
<img width="734" height="236" alt="image" src="https://github.com/user-attachments/assets/6d0de616-106d-4f58-a437-96f06649f391" />

#### Local Storage

The Agenda View defines new methods onto the firestore manager for reservations, which already implements local storage along with caching strategies of network falling down to cache. Additionally, availability is stored previously for tutor users upon login in in a Room serialized database, allowing the saving of document-like objects like the user document back in firestore.

<img width="776" height="507" alt="image" src="https://github.com/user-attachments/assets/ec836bc1-70e4-4a36-b83e-aa8ddf5d8241" />
<img width="612" height="793" alt="image" src="https://github.com/user-attachments/assets/f56f4d14-a1b7-4421-a775-1280a54930b1" />

This database also persist changes like updated prices or availability, allowing updated to be faster given the current value can be retrieved almost instantly for reference.

#### Multithreading

On one hand, the correct use of Dispatchers.IO for network and local storage along with the Dispatcher.Main to update the ViewModel state, which directly affects the UI. Al within the scope of the viewmodel assigned to the new Views. For example, we have its use in the data fetching for the agenda screen:

<img width="1045" height="390" alt="image" src="https://github.com/user-attachments/assets/bea6c460-9de6-467e-aebd-05f3c5cf458f" />

Furthermore, the FCM custom service works in a background thread upon new messages received, along with a runBlocking within an IO Dispatcher. This worked as an syncronous execution of the coroutine, which allowed the service to fetch and render the image of the corresponding peer. The reason we did not simply use the service lifecycle or "main thread" as it was in background was that its lifecycle was very short, leaving no time to fetch the image, furthermore preventing the notification builder from even initiating the notification.

<img width="984" height="433" alt="image" src="https://github.com/user-attachments/assets/c1cc030f-ea8b-4c42-8eb3-91a6a15cae24" />


#### Eventual Connectivity

On one hand, the responsive notifications are a online only feature, as it is mandatory to have internet connection to even received metadata of the message. Even if the image could not be fetched, an stablished general placeholder for it would cover just fine. Nonetheless, getting the notification and accessing the content related to it assumed we have connection, with the previous EC implemented in the views of the related entity (tutor profile or session detail) handling over.

As for the agenda, we worked upon the cached sessions and locally saved data to show both the most recently fetched sessions and the availability in the case of tutors. Nonetheless, if there were to be an error, the list of slots and session would be replaced by an error placeholder inviting the user to check on its connection, while also an error message indicating that any visible data could be outdated given it comes from cache, inviting the user to regain connectivity to ensure the data is up to date.

<img width="356" height="630" alt="image" src="https://github.com/user-attachments/assets/fcc10884-eae6-459b-8e56-c41600f98db6" />
<img width="359" height="623" alt="image" src="https://github.com/user-attachments/assets/bb40fc1d-9fe9-48de-8cfb-439b26da015c" />


### Santiago
#### Caching (Memory)
For the review detail flow, I implemented an in-memory cache using Android’s native LruCache.

Instead of serializing entire review DTOs through navigation or re-fetching the same review from Firestore, the app now stores recently opened reviews directly in RAM through ReviewLruCache.

The flow works like this:

When the user taps a review card, the review object is stored in cache using its Firestore document ID.
Navigation only passes reviewId.
ReviewDetailScreen retrieves the review instantly from RAM.

This reduced unnecessary Firestore reads, avoided large navigation bundles, and made the detail screen render immediately without waiting for network/database operations.

Additionally, cache hit/miss logs were added for debugging and profiling purposes.


#### Local Storage

The review history and PQR history screens rely on Firestore Offline Persistence as their main local storage strategy.

Instead of creating a separate Room database for these lists, the app reuses Firestore’s built-in local SQLite cache. This allows previously loaded reviews and PQRs to remain accessible even when the device temporarily loses connectivity.

The UI also reacts to connectivity changes through NetworkMonitor, showing offline banners while still rendering cached content already stored on-device.

This approach reduced architectural complexity while still satisfying the local storage and eventual connectivity requirements for Sprint 4.


#### Multithreading

All Firestore operations for review and PQR histories were implemented using coroutines and background dispatchers.

ReviewListViewModel and PqrListViewModel perform data loading inside:

viewModelScope.launch(Dispatchers.IO)

This prevents Firestore operations from blocking the UI thread.

The reviews history uses a reactive Flow backed by Firestore snapshot listeners, while PQR history uses suspend-based fetching depending on the screen requirements.

Additionally:

review filtering,
Firestore snapshot collection,
and state updates

were structured to avoid unnecessary recompositions and duplicated async work.


#### Eventual Connectivity

Eventual Connectivity

The review and PQR history screens were designed to continue functioning under unstable or missing connectivity.

Using NetworkMonitor, the UI reacts immediately when the device goes offline:

showing contextual offline banners,
disabling operations that require active synchronization,
while still rendering cached Firestore data already available locally.

Because Firestore automatically synchronizes pending updates once connectivity returns, the history views follow an eventual consistency model where:

“the latest known state is shown immediately, and synchronization happens transparently in the background.”

This was especially useful for read-heavy screens like histories, where responsiveness and continuity are more important than forcing constant live network access.



### Juan Pablo
#### Local Storage — Draft Persistence

The PQR creation form uses `PqrDraftManager`, a dedicated class backed by
`SharedPreferences`, to persist the user's in-progress form state across
navigation events and process death.

**How it works:**

- `PqrDraftManager` holds a single key (`pqr_draft_json`) in a private
  `SharedPreferences` file (`pqr_draft_prefs`).
- The draft is serialised to JSON with **Gson** on every user interaction
  (`onTypeSelected`, `onReasonSelected`, `onDescriptionChanged`,
  `onSessionSelected`) and written synchronously via `SharedPreferences.edit
  { putString(...) }` using AndroidX's KTX extension.
- On ViewModel initialisation (`init { loadDraft() }`) the saved JSON is
  deserialised back into a `PqrDraft` object and restored to the UI state.
- On successful submission `draftManager.clearDraft()` removes the key,
  so a stale draft never pre-populates a fresh report.

**Singleton safety:**

`PqrDraftManager` is instantiated once per process through a thread-safe
double-checked locking singleton (`@Volatile` + `synchronized`), provided
to the ViewModel via `PqrViewModelFactory`. This prevents multiple
instances from writing to the same `SharedPreferences` file concurrently.

```
User types → saveDraft() → SharedPreferences (JSON)
                                    ↓
App killed / navigates away → process restarts
                                    ↓
PqrViewModel.init → loadDraft() → form pre-populated
```

---

#### Multithreading — Coroutines & Structured Concurrency

All asynchronous work in `PqrViewModel` runs inside `viewModelScope`,
which is bound to the ViewModel's lifecycle and cancelled automatically
when the screen is destroyed.

**Session loading (`fetchSessions`)**

```kotlin
viewModelScope.launch {
    reservationRepository.getUserSessions(userId)
        .collect { sessions ->
            _uiState.update {
                it.copy(sessions = sessions.filter { it.status != "Pendiente" })
            }
        }
}
```

- `getUserSessions` returns a cold `Flow<List<SessionDto>>` backed by a
  Firestore `callbackFlow` with `.conflate()`.
- `.conflate()` ensures that if Firestore pushes a new snapshot while the
  collector is still processing the previous one, only the latest snapshot
  is delivered — intermediate states are dropped rather than queued.
- The `filter { it.status != "Pendiente" }` runs on the collection thread
  before touching the UI state, so the main thread only receives the
  already-filtered list.

**Report submission (`submitReport`)**

```kotlin
viewModelScope.launch {
    _uiState.update { it.copy(isLoading = true, error = null) }
    profileRepository.createPqr(request)
        .onSuccess { ... }
        .onFailure { ... }
}
```

- The HTTP call (Retrofit suspend function) runs on Retrofit's internal
  dispatcher (OkHttp thread pool), never blocking the main thread.
- `_uiState` is a `MutableStateFlow` updated with `.update {}` — the
  atomic lambda guarantees that concurrent updates do not produce a
  lost-write race condition.
- `isLoading = true` is set before the call and cleared in both the
  success and failure paths, so the spinner is always consistent with the
  actual network state.

---

#### Caching — Session List

The PQR form needs the user's past sessions to populate the optional
"link a tutoring session" picker. Rather than making a one-shot network
request, it subscribes to a **live Firestore snapshot listener**:

```
Firestore (remote) ──snapshot──▶ callbackFlow ──conflate──▶ PqrViewModel
                                                              ──filter──▶ UI
```

- The listener is registered when `fetchSessions()` is called in `init`
  and automatically cancelled when `viewModelScope` is cancelled (i.e.
  when the ViewModel is cleared).
- **No additional in-memory cache is needed** for this list because
  Firestore's SDK has its own on-device persistence layer: if the network
  is unavailable, the SDK serves the last known snapshot from its local
  cache and the Flow emits that data immediately, keeping the session
  picker populated even offline.

---

#### Eventual Connectivity

The form is fully aware of network state via `NetworkMonitor`, a
process-level singleton that wraps `ConnectivityManager.NetworkCallback`
and exposes a `StateFlow<Boolean>` (`isOnline`).

**UI layer (`PqrScreen`)**

```kotlin
val isOnline by NetworkMonitor.isOnline.collectAsState()

Button(
    onClick = viewModel::submitReport,
    enabled = !uiState.isLoading && isOnline   // disabled while offline
) { ... }
```

- The submit button is **disabled** whenever `isOnline` is `false`.
- The button label and icon switch from *"Send Report / send icon"* to
  *"No Connection / cloud-off icon"* to make the reason for disablement
  explicit.
- An inline error row appears below the session list with a `CloudOff`
  icon and the message *"Sin conexión. No es posible enviar el reporte."*

**Reactive reconnection:**

Because `isOnline` is a `StateFlow`, Compose recomposes automatically the
moment connectivity is restored — no polling, no manual refresh. The
button re-enables and the offline banner disappears as soon as
`NetworkMonitor` fires `onAvailable`.

**What works offline:**

| Capability | Offline behaviour |
|---|---|
| View the form | ✅ Fully functional |
| See session list | ✅ Served from Firestore local cache |
| Load a saved draft | ✅ Read from SharedPreferences |
| Save draft while typing | ✅ Written to SharedPreferences |
| Submit the report | ❌ Blocked — button disabled |

The draft persistence strategy complements eventual connectivity: if the
user fills in the form, loses connectivity before submitting, and closes
the app, the draft is preserved in `SharedPreferences` and automatically
reloaded the next time they open the creation screen.

## Flutter:
### Diego
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity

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

# Repositories Links
[Kotlin App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-KOTLIN](https://github.com/G45S4-ISIS3510-2026-1/G45-KOTLIN))
[Flutter App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-FLUTTER](https://github.com/G45S4-ISIS3510-2026-1/G45-FLUTTER))
[Backend Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-BACKEND](https://github.com/G45S4-ISIS3510-2026-1/G45-BACKEND))
[Analytics Initial Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-Analytics](https://github.com/G45S4-ISIS3510-2026-1/G45-Analytics))