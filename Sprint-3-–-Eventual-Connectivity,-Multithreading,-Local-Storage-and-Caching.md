# 1. Bussiness Questions Implemented:
- ## T2: Has an student scheduled a tutoring session with a tutor recently? In that case, we should notify the corresponding tutor as soon as possible, ensuring he/she is aware of the new assignment.

Rationale: Through push notifications and novelties displayed within the app, we ensure better user experience by handing the tutors live updates on their upcoming sessions, allowing them to prepare in advance.

- ## T2: Has one of the user's reservations been canceled or confirmed (changed status) by the other participant? In that case, we should notify about the cancellation/confirmation to either participant, ensuring clarity on the current status of the reservation.

Rationale: Similar as before, we enhance user experience by keeping all participants updated on any novelty concerning their sessions, as it could be whether or not the session was confirmed or canceled. In either case, this allows the user the maked further decisions in advance.

- ## T3: How many reviews have been submitted and how complex (long) have them been in the last month?

Rationale: Focusing on the reviews functionality, the usage count can indicate how relevant, helping us as developers to decide whether to optimize them or not. Furthermore, the length of said reviews can work as insight on whether users tend to write long or short reviews, helping us decide on whether to optimize the app for longer reviews, or maybe even discard typed reviews to simple ratings if they are not as used.

- ## T3: How many and how complex have been the PQRS filed in the last month.

Rationale: Similar to the previous one, it served to determine if the PQRS functionality is relevant or not, therefore, worthy of more or less space within our application. Evaluating the length and types of requests that are mostly sent, we can determine whether to optimize it or simply discard it, considering it is not a fundamental component of our application.

- ## T4: During which periods are tutoring sessions scheduled most frequently for each faculty, major, or skill?

Rationale: Given the link between skills/majors to tutors and between said tutors and sessions, when can determine which characteristics demands the most sessions. Said information can be valueble to third-party education institution hoping to offer more products of said subjects within the corresponding periods or seasons arround the year.

- ## T:* Which skill is the most sought-after during final exam periods?

Rationale: Similar to the previous one, this is an advantage for companies hoping to increase the consumption of their products directing them to those demanding more during the final exam periods. Nonetheless, this info can also improve the user experience within the app, as modification within our smart feature (tutor recommendation) and catalog to promote said tutors would help meet that need for education about the given skill/subject.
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



# 3. Eventual Connectivity
## 3.1 Flutter
### Diego

### Carlos 

## Eventual Connectivity Strategy Implementation

The app uses an eventual connectivity approach: most of the UI stays usable offline, and anything that must reach the backend is handled more strictly.

---

## 1. Centralized Connection Management

Connectivity is managed by a single `ConnectionService`:

* Singleton used across the app
* Confirms real internet access (not just “connected to Wi-Fi/data”)
* Shares a `hasConnection` state for the rest of the app
* Offers quick checks to guard network calls

This keeps behavior consistent across ViewModels and UI.

---

## 2. Action Blocking (Online-Only Flows)

A few actions require an active connection:

* PQR submission (blocked offline)
* Review submission (blocked offline)



### Mateo 
Implementación de conectividad eventual para que la app funcione con y sin internet.

**ConnectionService:**
- Singleton que monitorea el estado de la conexión en tiempo real
- Usa `connectivity_plus` para detectar cambios de red y `internet_connection_checker_plus` para verificar conectividad real
- Timer periódico de 2 segundos para mantener el estado actualizado
- Stream broadcast que notifica cambios de conexión a toda la app
- Método `checkAndExecute` que valida conexión antes de ejecutar acciones y muestra SnackBar si no hay internet

**Fallback en ViewModels:**
- `TutorViewModel`: si no hay conexión, carga recomendaciones desde cache local (siempre y cuando existan tutores visto recientemente en cache)
- `SessionViewModel`: si no hay conexión, carga sesiones desde cache local
- `AuthViewModel`: si hay cache de usuario y no hay internet, permite entrar a la app sin sincronizar con el backend

---

## 3.2 Kotlin
### Nicolas

To manage the connectivity status of our application, we implemented a NetworkMonitor, a singleton the offers a stateflow with a boolean value that indicated whether the apps is connected to a network. Using a networkCallback already implemented within its own thread back in the Android OS, it checks only on disconnection and reconnection to determine what features to show, block, and/or limit.

<img width="755" height="276" alt="image" src="https://github.com/user-attachments/assets/2d9fe9df-93f0-418a-bb8a-3a46879e1810" />


#### 1 Reservation Gateway-OnlineOnly:

Given the major rounds of verification on availability and the conflict there could upon concurrent scheduling under the same time slot, we decided to make the ReservationGateway online-only. On one hand, if a user attempts to access the gateway from a tutor, the button will be directly disabled:

<img width="359" height="591" alt="image" src="https://github.com/user-attachments/assets/06ae8ba4-8407-4bec-9f5f-8f17961bf729" />

On the other hand, if the user had the opportunity to enter the gateway, but lost connection mid selection, the submit option would be disabled, returning the user to the tutor detail to avoid any attempt to scheduled. This because of how volatile the availability information of the tutor can be, being of no use to queue the scheduling just to inform the users said slot had been taking while waiting to regain internet access.

<img width="367" height="778" alt="image" src="https://github.com/user-attachments/assets/cfc7d5cf-23e2-44b7-a04c-42e4dc9239b2" />
<img width="375" height="763" alt="image" src="https://github.com/user-attachments/assets/48df07ad-ac8a-486f-90ab-85db521b2249" />

* Reservation Summary/QR confirmation (cached):

The summary suffers similarly but not as harshly. Through some caching, certain sessions/reservations that were retrieved while being online can still be access, but with the disadvantage that no modification can be made. That includes cancelling and confirming, reason why the QR scanner is disabled without connection. Furthermore, we always warn the user thatm due to lacking connection, the given information of the status could by stale, advising them to check later with better connection.

<img width="377" height="698" alt="image" src="https://github.com/user-attachments/assets/5a9f1a1b-d794-48da-9a48-0c6177d5dbbb" />
<img width="377" height="782" alt="image" src="https://github.com/user-attachments/assets/c0669a0d-a53d-46f3-8f04-01c5ae94ffb7" />
<img width="366" height="728" alt="image" src="https://github.com/user-attachments/assets/3f4af9e5-7b21-44b6-8481-fb1b847197da" />

Furthermore, in the case no session was saved (started without connection), we place an placeholder that indicated whether that missing data is due to not having connection or simply because back in the DB there is no record.

<img width="371" height="568" alt="image" src="https://github.com/user-attachments/assets/ad0d2901-7f40-4984-83f3-29d2e4d72cca" />
<img width="371" height="479" alt="image" src="https://github.com/user-attachments/assets/8a6bfe9e-a0fd-4252-940c-4f7e1d24143d" />

(This widget or placeholder is shared in most listings around the app)

* Smart feature/Tutor Recommendation:

As done before, through caching we are able to save the last given recommendation. In this case, the smart feature is a Network falling back to cache feature, so if by any chance the connection is lost, it will retrived the last saved recommendation to maintain the appearance.

<img width="371" height="715" alt="image" src="https://github.com/user-attachments/assets/068a6fe4-8fa6-4472-9aed-cde820dd5b92" />

In the case no recommendation where to be saved (like having lost connection and never refreshing), it will show the same placeholder as with the listed reservations/sessions.

* Novelties/Notifications:

As with reservations, the is a managed cache that saves certain unread novelties within the flow. However, unlike the sessions, given that novelties are exclusive to one user, and the relevance of whether they are read (meaning marked as read in the DB) or not is questionable, we allowed it to be offline, queueing the marking in local storage, waiting for connectivity to send said marking to the db without having real effect on other data components due to their almost null cohesion. Ofcourse, so the user is aware it is offline, we warn him/she so it can be understood that novelties that have been sent may not be visible due to the flow being currently blocked.

<img width="378" height="692" alt="image" src="https://github.com/user-attachments/assets/92cc77f2-f99a-4c8c-a253-5764c5360475" />
<img width="359" height="672" alt="image" src="https://github.com/user-attachments/assets/c6ba4c34-f9c5-4240-a71c-bec298f8fbf1" />


* CA Feature/ LiveTheme:

This feature is purely device dependent, so there is no blocking or interferance due to connectivity issues.

### Juan Pablo
#### 1. Online First, Falling Back to Cache

This is the primary strategy used in `loadMajors()` and `loadSkillsForMajor()`.

- **The Intent:** The app always prefers fresh data from the API to ensure the user sees the most up-to-date academic information.  

- **How it works:** When these functions are called, the code first checks `NetworkMonitor`. If online, it attempts a network request.  

- **The Fallback:** If the network request fails (`onFailure`) or if the monitor detects the device is already offline, the code immediately switches to `draftManager.getMajors()`. This ensures the UI remains functional by populating the list with cached data instead of an empty state.

---

#### 2. Strictly Online (Synchronization Gate)

For the `publishProfile()` function, the strategy shifts to **Strictly Online**.

- **The Intent:** Unlike browsing data, sending data to change a user's status to a tutor cannot be done partially or offline without complex conflict resolution.  

- **How it works:** The `NetworkMonitor` acts as a Gatekeeper. If `isOnline` is `false`, the process is aborted before any code is executed.  

- **Why:** This prevents "out-of-sync" states where a user might think they've successfully registered when the server hasn't actually received the information.

---

#### 3. Automatic Recovery (Reactive Reconciliation)

This is implemented in the `observeNetwork()` function.

- **The Intent:** To minimize user frustration by automatically fixing "Error" states.  

- **How it works:** The ViewModel subscribes to the `NetworkMonitor.isOnline` flow.  

- **Concept:** When the monitor signals a transition from offline to online (`true`), and the app is currently in an error state (empty majors), it automatically triggers `loadMajors()`. This is an **Automatic Reconciliation** strategy—the app "heals" itself as soon as the environment allows, without the user having to press a refresh button.

---

#### 4. Reactive UI State

- **The Intent:** To provide transparent feedback about the connectivity strategy being used.  

- **How it works:** The `isOnline` status from the monitor is mapped directly into the `BecomeTutorUiState`.  

- **Concept:** This allows the UI to show the "Offline Banner", telling the user: *"We are currently in Fallback Mode (using local drafts)"*. This manages user expectations by explaining why they can't publish yet, even if they can still fill out the form.
### Santiago
* **Strategy:** **Online First (Network Falling back to Cache).**
* **Description:** The application prioritizes fetching profile and session data from the Render backend. If the `NetworkMonitor` detects a lack of connectivity or if the backend request fails, the app performs an automatic "fallback" to the local database (**Room**). 
* **Managed Scenario:** If a student logs in and subsequently loses connection, they can continue to view their profile information and account status because the credentials and User DTO were persisted in the `AuthHolder` and the local database.
# 4. Multithreading
## 4.1 Flutter
### Diego
### Carlos
This app is designed to feel smooth and responsive by making sure time-consuming tasks—especially network requests—don’t run on the main UI thread. Instead of “pausing” the interface while data loads, it uses asynchronous, non-blocking code so users can continue interacting with the app without lag.

---

## 1) Async/Await for Backend Requests

All backend calls are handled with async/await in the repository layer, including:

- PQR actions (`PqrRepository`)
- Reviews (`ReviewRepository`)
- User-related operations (`UserRepository`)

Because these requests run asynchronously, the app can fetch or send data in the background without freezing the screen.

---

## 2) FutureBuilder for Rendering Async Data

For UI that depends on data loading in the background, the app uses `FutureBuilder`. A good example is:

- Loading and displaying the PQR list (`pqr_page.dart`)

This makes it easy to show a loading indicator right away and then automatically update the UI as soon as the data is ready—no extra refresh handling needed.
### Mateo

## Multithreading Implementation Using Dart Isolates in `ConnectionService`

### **Connection Check Isolate**
- A separate `Isolate` is spawned when the service initializes  
- The isolate runs on its own thread and checks connectivity every 10 seconds using `InternetConnection().hasInternetAccess`  
- Communication between the isolate and the main thread is handled through a `SendPort` and `ReceivePort`  
- The main thread receives the connectivity result and updates the state without blocking the UI  
- A `stopIsolate()` method is provided to terminate the isolate and free resources when needed  

## 4.2 Kotlin
### Nicolas

### Dispatcher(IO) for database/API, withContext(Dispatcher.Main) for uiState.update:
Following the multhreading logic in which background threads are destined to long/time consuming processes while the main for direct changes and interaction with the UI, I delegated all calls to the API in the gateway and summary of reservations (to submit, cancel, and/or confirm) to said dispatcher(IO) within the corresponding viewModelScope, while the updates of said viewModel states where done with the Dispatcher(Main):

Example (Gateway fetching of tutor availability):
<img width="913" height="369" alt="image" src="https://github.com/user-attachments/assets/10a1ed66-748d-4e1b-8e88-d44e43ce9cbf" />

While the direct apiCall method in the repository is handled by the higher IO background thread pool of the dispatcher, the changes in the selectionState or uiState are done within the context of the main thread (Dispatcher.Main), ensuring the quickest and most direct update of the UI.

### Flows
As done before with stateFlows to release information of the uiState to the views, another coroutin element I implemented where flows connected to firestore that retrieve live information from our db. Unlike the apiCalls, the information is constant and therefore most be handed directly to the main thread, ensuring the GUI is updated as soon as new information is received. This is done both for the listed novelties and the listed reservations/sessions:

<img width="935" height="721" alt="image" src="https://github.com/user-attachments/assets/a312b693-c248-4936-8303-15c4006501f1" />

Firestore helps on the configuration of said flows, which as any corouting can be limited to a scope (in this example, de viewModelScope). Once said scope is closed, the listener on the viewModel that constatly updates (.collects upon changes), lets say, the list of unread novelties, is unregistered and the thread closes until the scope (viewModel) is reponed.

### HandlerThread

Despite later realizing the light sensor has few to no impact on the main thread, I decide to implement its, once again, flow under a HandlerThread, which is basically a custom background ThreadPool with its own queue destined exclusively to handle the flow of lux information from the sensor, updating a singleton given to the custom them constructor. In case something where to happen o the sensor, even if not major, this would detatch the lightListener logic from the main thread. Furthermore, it allows to have full control over the thread, deciding when to pause (onStop) an resume (onStart) its use upon the app's lifecycle, which helps on saving resources/battery from a sensor collecting data for no purpose.

<img width="775" height="430" alt="image" src="https://github.com/user-attachments/assets/472672eb-d893-4eed-8ce4-e1b39389db68" />
<img width="572" height="257" alt="image" src="https://github.com/user-attachments/assets/0d368185-9768-4bd5-a7a6-ef876e06ba45" />
<img width="321" height="229" alt="image" src="https://github.com/user-attachments/assets/4a8edbdb-0623-4978-8277-892c55fdc6ca" />



### Juan Pablo
In the current implementation of the project, we follow a strict **Multithreading Strategy** using Kotlin Coroutines to ensure the application remains responsive and efficient.

The strategy revolves around selecting the appropriate Coroutine Dispatcher based on the type of work being performed:

#### 1. Dispatchers.IO (Network & Disk Operations)

This is the primary dispatcher used in `BecomeTutorViewModel` and `TutorRepository`. It is designed to offload blocking tasks from the Main thread.

- **API Calls:** All requests to the backend (fetching majors, skills, and updating profiles) are wrapped in `withContext(Dispatchers.IO)`. This prevents the UI from freezing while waiting for a server response.  

- **Local Storage:** Operations involving the `BecomeTutorDraftManager` (saving/loading drafts and caching lists to disk) are executed on this dispatcher. Since reading from and writing to disk takes time, we ensure it doesn't block user interactions.

---

#### 2. Dispatchers.Default (CPU-Intensive Tasks)

We use this dispatcher for tasks that require significant calculation or data processing.

- **Filtering & Sorting:** In the Tutor Catalog, when a user types in the search bar or changes the sorting order (e.g., "Best Rating"), the logic to filter the list is executed on `Dispatchers.Default`.  

- **Why:** Processing a large list of tutors is a CPU-bound task. By moving it to this dispatcher, we keep the Main thread free to handle animations and touch events, ensuring a smooth 60fps experience.

---

#### 3. Main Thread (UI Updates & State Management)

The `viewModelScope.launch` by default starts coroutines on the Main thread.

- **State Updates:** We use this thread to call `_uiState.update { ... }`. Since Jetpack Compose observes this state, updates must happen on the Main thread to trigger UI recomposition safely.  

- **Network Monitoring:** Observing the `NetworkMonitor` flow happens on the Main thread so the UI can instantly react (showing/hiding banners) when the connection status changes.

---

#### 4. Structured Concurrency

- **viewModelScope:** All background work is tied to the lifecycle of the ViewModel. If the user navigates away and the ViewModel is cleared, all pending network calls or background tasks are automatically cancelled, preventing memory leaks and unnecessary data usage.  

- **withContext vs launch:** We use `launch(Dispatchers.IO)` for "fire-and-forget" tasks (like saving a draft) and `withContext(Dispatchers.IO)` when we need to wait for a result (like fetching a list) before continuing the logic on the Main thread.

---

This separation of concerns ensures that I/O bound work never blocks CPU bound work, and neither ever blocks the User Interface.

### Santiago

### Santiago
* **Strategy:** **Coroutines with Dispatchers.IO.**
* **Description:** To prevent blocking the Main Thread and ensure a smooth UI (60 FPS), all read/write operations in the Room database and API calls to Firebase/Render are executed on background threads.
* **Implementation:** `viewModelScope.launch(Dispatchers.IO)` is utilized within the authentication and profile-saving flows, ensuring that heavy data processing does not impact the user experience.
# 5. Local Storage
# 5.1 Flutter
### Diego
### Carlos
The app keeps a few things saved on the phone so it feels faster and doesn’t fall apart when the internet is weak or gone. It stores data using **SharedPreferences**, and sometimes holds small values in memory while the app is open.

---

## What gets saved

Here’s what the app stores locally:

* **User session:** so the user stays logged in after signing in  
* **PQR draft:** so form progress isn’t lost if the app closes or the connection drops  
* **Reviews:** saved after they load once, so they show up quicker next time  
* **PQRS:** cached after a successful fetch for faster reloads  
* **Favorites:** stored on the device so they’re available instantly  

---

## How it works

The caching rules are simple:

* **Save it:** after the backend responds successfully  
* **Use it:** when the phone is offline or a request fails  

That way, the app can still show useful content and stay usable even with bad connectivity.

---

## Why it helps

This setup:

* keeps users from losing what they typed  
* makes screens load faster  
* gives a backup when the backend can’t be reached  
* avoids calling the network more than needed  
### Mateo

## Local Storage Implementation Using `SharedPreferences`

### **Stored Data**
- Authenticated user: cached after login and backend synchronization  
- Student and tutor sessions: stored after each successful fetch  
- Tutor catalog: stored after each successful load  
- Recommended tutors: stored after each successful fetch  
- Recently viewed tutors (`RecentViewedService`): persisted across sessions for the recommendation system  

### **Strategy**
- **Write:** whenever the backend responds successfully  
- **Read:** when there is no connection or the backend request fails  

# 5.2 Kotlin
### Nicolas

### Room Database: Cache fallback for recommendations

As recommendations needed online-always due to the machine learning behind in the back, we decided to at least save the last recommendation to keep the normal structure of the UI. In order to do so, I implemented a Room database that everytime a successfull call to api is done, saves said recommendation, so in the case a api call fails or there is no connection, that saved recommendation is the one displayed.

<img width="789" height="808" alt="image" src="https://github.com/user-attachments/assets/c9c00cd7-4f8c-45a3-ba27-d3f51eb5ca37" />
<img width="1086" height="767" alt="image" src="https://github.com/user-attachments/assets/14be3f24-f014-4057-b59e-2f85f6fe3cc8" />

In this case, being a Network falling back to cache.

### Search History Shared Preferences:

Unlike the database this preferences serves no caching strategy, by works as a fundamental part of the smart feature. Rather than sending constantly the user's search history to the back, we save in a reduced queue the ids of said tutors every time the user visits their details, being that list of ids the ones send to the back to perform the smart feature.

<img width="949" height="630" alt="image" src="https://github.com/user-attachments/assets/657b31d4-5168-46cc-b219-495a14dd0328" />

### Theme Configuration Datastore Preference:

Once again, this served no cachin strategy but a user configuration. In order to share the defined configuration and its modification on whether or not to use the dynamic theme, I implemented a datastore with said boolean preference. Furthermore, upon further research I realised about the risks behind using SharedPreferences given how they can block the main thread through commits, which is something I avoided and did not have to consider when using datastore, resulting in an effective, thread-safe measure to save that preference.

<img width="772" height="780" alt="image" src="https://github.com/user-attachments/assets/c79b78e4-d0e8-4e7c-a5c8-19f400f1c72e" />




### Juan Pablo
#### Persistent Drafts (SharedPreferences)

The primary strategy for managing user progress in long forms is a persistent draft system, handled by the `BecomeTutorDraftManager`.

- **Purpose:** It saves the state of the "Become a Tutor" flow, including selected skills, majors, session price, and availability.  

- **Mechanism:** Every time the user interacts with the form (e.g., toggling a skill or updating a price), the `saveDraft()` function is triggered. This serializes the current UI state into JSON and writes it to disk.  

- **Reliability:** Because this is stored on disk, the user can close the app or experience a crash and return later to find their progress exactly where they left it.

### Santiago
* **Strategy:** **Local Storage with Room (SQLite) and JSON Serialization.**
* **Description:** A structured local database (`AuthDatabase`) was implemented to serve as a persistence layer for the user profile and active session. This layer ensures that critical student information is immediately available, removing total dependency on network latency during each login.
* **Technical Detail:** To overcome SQLite's limitations with non-primitive data types (such as tutor skills or Firebase metadata), custom **TypeConverters** were developed using the **Gson** library. 
* **Functionality:** This mechanism allows for the serialization of complex objects into JSON strings for physical storage and subsequent deserialization back into Kotlin objects when queried. The architecture ensures data integrity through the use of **Data Transfer Objects (DTOs)**, allowing the app to reconstruct the user state locally with identical precision to the server's response.
# 6. Caching Strategies/Structures
# 6.1 Flutter
### Diego
### Carlos
The app uses a simple caching approach to keep things fast and usable even with bad internet. Data that needs to persist is stored in **SharedPreferences**, and temporary data is kept in memory while the app is running.

---

## 1) SharedPreferences

Used to store:

- User session (keep user logged in)  
- PQR drafts  
- Cached reviews and PQRS  
- Favorites  

It’s lightweight and enough for this app without needing a database.

---

## 2) Cache-Aside Strategy

The app tries the backend first. If it fails, it uses cached data.

- Success → save locally  
- Failure → load cache  

This keeps data fresh but still works offline.

---

## 3) In-Memory Data

Some data is kept in memory:

- User info (AuthViewModel)  
- Tutor/review lists  

This avoids repeated API calls and makes navigation faster.

---

## 4) Defensive Parsing

The app handles different response formats (list or `{ data: [...] }`) to avoid crashes if the backend changes.

---

### Mateo

## Cache Strategy Implementation in RAM and Disk

### **RAM Cache**
- `TutorViewModel` keeps the list of tutors and recommended tutors in memory while the app is active  
- `SessionViewModel` keeps the student and tutor sessions in memory  
- `AuthViewModel` keeps the current user in `userCache` for immediate access without reading from disk  
- `RecentViewedService` keeps the IDs of recently viewed tutors in RAM and syncs them with `SharedPreferences`  

### **Disk Cache (SharedPreferences)**
- Cache-aside pattern: data is fetched from the backend, stored on disk, and served from disk when no network is available  
- Duplicate control in recommendations using `lastLoadedIds` to avoid unnecessary backend calls  
- Native windowing with `SliverList` to avoid keeping all widgets in memory at the same time 

# 6.2 Kotlin
### Nicolas

### Firestore internal caching:

This is a caching strategy already implemented with the firestore SDK, which could also be mentioned for the local storage it handles. Basically, queries made directly through firestore's SDK save documents in a local storage cache with a Network falling to cache logic. If there is connection, we ask directly to the firestore db. If there is not, every query is left in queue (writes) while read can be done upong the saved documents, waiting for the information to by synced once connectivity is recovered.

### LRU Cache for session details:
As a more manual implementation in memory/RAM rather than in disk, I implemented a LRU cache for the details of the sessions. The cached information was limited to the same document in firestore (very reduced size), and a timestamp to check on the longevity of the cache. Applying a Cache then network strategy, the repository directly handles out the cached session if it has not been more than 2 minutes. If that is not the case, it falls back to network to check for a more updated instance. Furthermore, if the consult ot firestore fails or there is no connection, the cache is given out directly, alway warning the user that said data could be outdated due to the lack of connection.

<img width="578" height="287" alt="image" src="https://github.com/user-attachments/assets/477f26de-8034-4e79-8a62-107f6c4752d4" />

<img width="1105" height="517" alt="image" src="https://github.com/user-attachments/assets/416dd4b6-7e17-4624-ae06-86ac429d6643" />

<img width="874" height="710" alt="image" src="https://github.com/user-attachments/assets/30ef6954-8316-4803-8337-746835410265" />


### Juan Pablo
#### In-Memory Caching (LruCache)

Used primarily in the Catalog and Tutor Details (`TutorRepository.kt`), this strategy stores data in the device's RAM for instant access during a single app session.

- **Strategy:** Cache-Aside / Lazy Loading.  

- **How it works:** When you request a tutor's details or reviews, the app first checks the memory cache. If the data is there (a "hit"), it is served instantly. If not (a "miss"), it fetches it from the API and saves it in the cache for next time.  

- **Capacity Management:** We use an `LruCache` (Least Recently Used), which automatically removes the oldest or least-viewed data when the memory limit is reached (e.g., keeping only the last 20 tutors viewed).  

- **Benefit:** This makes navigating between the list and details feel instantaneous and saves data by not re-downloading the same profile multiple times.

### Santiago

### Santiago
* **Strategy:** **Disk & Memory Caching with Coil.**
* **Description:** The **Coil** library was implemented to manage image loading (such as tutor photos fetched from the backend).
* **Functionality:** Coil automatically manages a memory cache for instant access and a persistent disk cache. If the user closes the app and reopens it without internet, the profile and tutor photos remain visible as they are retrieved directly from internal storage, significantly improving perceived quality and system robustness.


# Ethics Video:
https://www.youtube.com/watch?v=FChNZF0N7nE

# Repositories Links
[Kotlin App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-KOTLIN](https://github.com/G45S4-ISIS3510-2026-1/G45-KOTLIN))
[Flutter App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-FLUTTER](https://github.com/G45S4-ISIS3510-2026-1/G45-FLUTTER))
[Backend Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-BACKEND](https://github.com/G45S4-ISIS3510-2026-1/G45-BACKEND))
[Analytics Initial Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-Analytics](https://github.com/G45S4-ISIS3510-2026-1/G45-Analytics))