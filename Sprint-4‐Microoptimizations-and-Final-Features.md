# Value Proposition
# Micro-optimizations
## Kotlin
### UI rendering
### Memory Management
### (Multi)Threading
## Flutter
### UI rendering
### Memory Management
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