# Value Proposition
# Micro-optimizations
## Kotlin
### UI rendering
### Memory Management
### (Multi)Threading
## Flutter
### UI rendering
This part of UI rendering, is the frame when we click on the catalog.
![alt](https://github.com/G45S4-ISIS3510-2026-1/G45-WIKI/blob/main/Captura%20de%20pantalla%202026-05-23%20a%20la(s)%200.03.24.png)
### Memory Management
### Memory Management

For Sprint 4, several memory management and micro-optimization strategies were implemented in Flutter in order to reduce memory pressure, avoid duplicated listeners, improve Firestore resource handling, and optimize rendering performance.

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
### (Multi)Threading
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
#### Local Storage
#### Multithreading
#### Eventual Connectivity
### Carlos
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
### Mateo
#### Caching (Memory)
#### Local Storage
#### Multithreading
#### Eventual Connectivity
# Ethic reflection:
[Video](https://www.youtube.com/watch?v=wCp_3Wb8NZc)