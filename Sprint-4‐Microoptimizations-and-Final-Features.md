# Value Proposition
# Micro-optimizations
## Kotlin
### UI rendering
### Memory Management
### (Multi)Threading
## Flutter
### UI rendering
### Memory Management
### Memory Management

For Sprint 4, several memory management and micro-optimization strategies were implemented in Flutter in order to reduce memory pressure, avoid duplicated listeners, improve Firestore resource handling, and optimize rendering performance. :contentReference[oaicite:0]{index=0}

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

### Historial de Reservas
Se implementó una nueva pantalla de historial de reservas conectada a Firestore utilizando carga asíncrona y persistencia offline automática.

La funcionalidad fue modularizada en:
- `ReservationHistoryPage`
- `ReservationHistoryList`
- `ReservationHistoryCard`

Además:
- Navegación desde Profile.
- Soporte offline gracias al cache automático de Firestore.
- Separación visual entre historial de estudiante y tutor.

---

### Historial de PQRs
Se implementó una nueva pantalla de historial de PQRs utilizando streams/snapshots de Firestore.

Características:
- Actualización en tiempo real.
- Soporte offline automático.
- Cards modulares reutilizables.
- Navegación desde el menú Profile.
- Diseño visual consistente con la aplicación.

Archivos creados:
- `pqr_history_page.dart`
- `pqr_history_list.dart`
- `pqr_history_card.dart`

---

### Historial de Reviews
Se implementó una nueva pantalla de historial de reviews conectada directamente a Firestore.

Características:
- Streams en tiempo real.
- Cache automático.
- Cards modulares.
- Actualización parcial de UI.

Archivos creados:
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