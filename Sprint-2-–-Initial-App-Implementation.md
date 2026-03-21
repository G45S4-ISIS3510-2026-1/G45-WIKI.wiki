# Business Questions

## BQ 1 
Which services and in which code sections are most crashes/bug reports presented? **(Type 1)** 

Rationale: Understanding where crashes and errors occur most frequently allows the team to prioritize fixes in the most critical parts of the application. This improves overall app stability, enhances user experience, and ensures development efforts are focused on high impact issues rather than minor or isolated bugs.

## BQ 2 
Has a recently/previously scheduled tutor changed his/her tariff within the last 24 hours? **(Type 2)**

Rationale: One of the main pain points when scheduling private tutoring sessions is the pricing, as it tend to be a bigger expense on the side of the tutoree. By checking on possible price changes on tutors the users tend or wish to book a session with (favourite tutors for example) and notifying the users, we enhance their user experience, offering them the opportunity of being aware of raises or decreases on prices, therefore, taking care of the assets they plan on investing in the tutor.


## BQ 3 
Is the next scheduled session within the next 24 hours, giving us enough time to notify either the student or tutor about any novelty? **(Type 2)** 

Rationale: The rationale for this business question centers on operational reliability and the mitigation of "no-show" costs, which are the primary sources of friction in a tutoring ecosystem. By proactively identifying sessions within a 24-hour window, the business transitions from a reactive model to a predictive one, creating a critical buffer zone that allows both students and tutors to manage "novelties"—such as sudden illnesses, scheduling conflicts, or technical issues—before they result in lost revenue or wasted time. This 24-hour lead time serves as a psychological commitment point that significantly improves attendance rates and stabilizes the tutor's income stream. Furthermore, implementing this check as an automated background process demonstrates platform reliability, reducing "academic anxiety" for the student and fostering long-term user trust and retention by ensuring the service remains consistent even when the original plan requires adjustment.

## BQ 4
How many times/for how long has the user checked reviews of a professor before scheduling a session? **(Type 3)** 



Rationale
We want to see what people really do right before they book. More specifically: do reviews play a role in the decision, and does spending more time reading them make someone more likely to schedule a session? To capture this, we track three events: view_tutor_profile: fired when the user opens a tutor’s profile, time_spent_on_reviews: tracks how long the user is actively in the reviews section (not just sitting on the profile page), schedule_session: fired when the user successfully books

What this helps us measure:
Once those events are in place, we can pull out a few practical signals:

How long it takes to book:
The time between the first profile view and the final booking event.

How often users “double-check”:
How many times someone comes back to the same tutor’s profile/reviews before they book.

Whether reviews are linked to conversion
Compare booking rates between users who spend time reading reviews and users who don’t, and see if more review time lines up with higher booking likelihood.

## BQ 5
Which have been the most used filter/order categories for tutor search? **(Type 3)** 

Rationale:
THe purpose of this question is to determine how users interact with the filter and ordering options when browsing for tutoring options. By measuring this, it allows the team to determine which filters to prioritize, which ones could be deleted or improved and overall, how to update these features to create a better interaction of the user with the app.

## BQ 6
Which tutors/tutor profiles (faculty, subjects, skills, etc) have received the highest ratings and/or retention? **(Type 4)**

Rationale: The purpose of this question is to determine which tutor characteristics, including faculty affiliation, subject expertise, and specific skills, are associated with the highest student ratings and the strongest retention levels. Understanding these patterns allows the organization to identify which tutor profiles consistently generate better outcomes. With this insight, the business can focus recruitment and training efforts on the attributes that truly impact student satisfaction, improve the matching process between students and tutors, and strengthen long-term engagement. This contributes to higher service quality and more efficient resource allocation across the tutoring operation.

# Analytics pipeline

## BQ 1 

To address the business question, we implemented a module-based traceability approach. Instead of relying solely on the stack trace (which can sometimes be too generic), we inject a dynamic metadata field, current_service, into the application's global error context.

Each screen in the architecture (Auth, Home, Reservation) acts as a context provider. When the user enters a section, the AnalyticsManager updates this key within the Crashlytics execution context. This ensures that any exception, even unhandled ones, is automatically associated with the responsible service, enabling immediate root-cause analysis.

![BQ1analytics drawio](https://github.com/user-attachments/assets/63fab71d-c880-40b4-a9ea-68045e272d0c)

---
## BQ 2

<img width="1279" height="419" alt="image" src="https://github.com/user-attachments/assets/780246b7-3fee-4f5b-aa09-23eb4bb0657e" />

## BQ 3
The flow begins in the App Layer, where a user interaction triggers a session creation event via a POST request to the FastAPI Backend, which serves as the central orchestrator to persist the data into the Database. To solve the time-sensitivity of the business requirement, the pipeline employs a decoupled background loop that proactively queries the database for any sessions scheduled within the critical 24-hour window. Once these upcoming sessions are identified, the backend triggers an integration with Firebase (FCM) to dispatch push notifications, which are then delivered to the Recipient's Application to provide the necessary lead time for both parties to confirm their attendance or report any novelties before the session begins.
![Blank diagram(1)](https://github.com/user-attachments/assets/61ec1a85-298e-4b6a-a1af-fcc985914a4e)

## BQ 4
To figure this out, we instrumented the app so we can see what people do right before they book a session.

In Firebase Analytics we track three moments in that flow:

view_tutor_profile — when someone opens a tutor’s profile
time_spent_on_reviews — how long they actually spend in the reviews area (seconds)
schedule_session — when they kick off the booking step

We also attach basics like tutor_id to each event so we can follow the full path for a specific tutor instead of mixing everything together.

Once that data is coming in, we can answer a few practical questions:

How long booking usually takes
For example, the time between a first profile view and the booking event.
Whether people come back before committing
Some users book right away, others check the same tutor a few times. Repeated profile views make that visible.
If reviews seem to move the needle
We can compare booking rates for users who spend time reading reviews vs. users who don’t, and then look at whether more review time tends to line up with more bookings.

The diagram below shows the full flow from the in-app actions we track to the insights we use on the business side.

<img width="1701" height="575" alt="BQ4V2" src="https://github.com/user-attachments/assets/3da4346c-e17b-4898-a54a-32804213f6c9" />

## BQ 5


<img width="2021" height="821" alt="BQ5" src="https://github.com/user-attachments/assets/1bbd8d19-7924-4728-8832-daa5ee9dc53b" />


## BQ 6

To address this business question, the system captures every student–tutor interaction through the Tutoring UI and Review UI, enriching each event with the tutor’s profile attributes such as faculty, subject and skills. All reviews and session completions are stored in the backend and centralized in the Reviews Collection. The analytics engine processes these records to compute aggregated performance metrics including average rating and retention indicators. These insights are then delivered to the analytics dashboard, enabling the business to identify which tutor profiles consistently achieve the highest ratings and student return rates.

<img width="858" height="431" alt="image" src="https://github.com/user-attachments/assets/4041496d-2b75-4841-81eb-62bb5bea101b" />


# Architectural Design

## Architecture Styles:

It is worth mentioning that, given that we worked our backend under a single module to serve as an API REST, the communication between this and the frontend module (app) is mainly call/return based. This also applies to the api-call made to the different external apis from firebase services. Nonetheless, further communication and behaviour shows aspecto of other architecture styles that we are going to see next.

### Event Based + Call Return (Own Backend Interaction):

<img width="1148" height="585" alt="image" src="https://github.com/user-attachments/assets/00a6adf9-9fd3-4247-a28f-d20b5e694e72" />

As mentioned before, the main communication flow among our modules is based on a call/return style, in which our client (app) requests services or actions over the firestore database through API calls to the backend, which then regulates communication with firestore. In this way serving the client needs only when needed, equally being present on the authentication features regulated between the app and the Firebase auth module. 

Nonetheless, features like the notifications act upon an evento caused by a user requested, deploying FCM push notifications on users that didn't requested them. In this sense, serving as an evento/based style, as it would not be efficient to have users asking on the existance of a message they are not aware about in the first place.

### DataFlow (Analytics Engine)

<img width="1277" height="611" alt="image" src="https://github.com/user-attachments/assets/92541fe8-00f1-4896-acf4-78d16696b0f0" />

As for the analytics side of our Project, once again, communication is regulated on a call/return style, yet the path data has to follow in order to result in usable information for our analytics engine assumes a data flow style. As seeing inthe diagram, "data flows" from the users interaction registered both in GoogleAnalytics and our backend, which then serve as datasources for the analytics engine, in charge of transforming the data into visual information for our future analytics frontend.

## Architectural Pattern (MVVM):

<img width="997" height="275" alt="image" src="https://github.com/user-attachments/assets/01e529a5-61b4-4691-b8b8-546dc1f84f3f" />

Rationale: We use the MVVM pattern in both the Kotlin and Flutter versions of the tutoring app because it cleanly separates UI from business logic, which is crucial when handling dynamic data such as tutor ratings, session history and user actions. The ViewModel manages state and transforms data for the interface, keeping the View simple and reactive while the Model handles all backend and domain operations. This makes the app easier to maintain, test and scale across two different technologies while preserving identical behavior and user experience on both platforms.

### LoginView Example:

<img width="812" height="526" alt="image" src="https://github.com/user-attachments/assets/c8fe9913-fbbb-4de5-a23d-13698db190da" />

## Design Patterns:

### Repository

<img width="1000" height="409" alt="image" src="https://github.com/user-attachments/assets/64f52c09-3b6d-4085-9609-d59803704051" />
We ended up putting a repository layer in the middle because having ViewModels talk to three different places got messy fast. One screen would read from local storage, another would pull from Firebase, and someone else would call the API straight from the ViewModel. It worked until it didn’t. With the repository, the screens just ask for the data and don’t care where it comes from. The repository makes the call on our behalf—use cached data if it’s still valid, otherwise fetch fresh data and update what’s stored. The big win is consistency: one set of rules for data access, instead of each ViewModel doing its own version.

### DTO and DAO

<img width="768" height="520" alt="image" src="https://github.com/user-attachments/assets/f291efb4-773b-49bb-ad77-08bc70aead63" />

Furthermore, some of these repositories where asisted by DAO in the management of local DTOs, specifically of the logged user data. Even though the use of local storage through Android Room forced us to implement the DAO pattern, it serves its purpose to simplify the CRUD operation over a miniscule, yet relevant piece of data. As seen in the diagram, the DAO defines crud operations over the UserDTO, which are then implemented by the native room database, which the repository (in our case, auth repository) the refers to to get the implemented DAO and execute the corresponding operations (save the local user when loggin in, erase it when loggin out, etc).

### Singletons
<img width="671" height="174" alt="Singleton" src="https://github.com/user-attachments/assets/1283cfd4-edcf-4ec0-9594-dc6c480c92d7" />

We made AuthViewModel a singleton so there’s only one place in the app that owns the login state.

It stores the signed-in user and can pull that user back from cache when the app starts up. Because every screen uses the same instance, HomePage, CatalogPage, and TutorProfilePage all see the same user without drifting out of sync.

Under the hood it’s the classic setup: _instance + getInstance() for access, plus _cachedUser for the cached user. getCachedUser() and handleLogin() are the main entry points for reading and updating that state.

Net effect: one source of truth for auth, fewer bugs from duplicate instances, and less repeated work.
### Observer

![Observer drawio](https://github.com/user-attachments/assets/55289c82-fd11-4c41-bc5e-b97246fbebba)

rationale: This diagram represents the Observer Pattern implemented through Kotlin StateFlow and Jetpack Compose:
Subject (HomeViewModel): Manages the state and updates it by emitting new immutable instances of HomeState into the StateFlow.
Observable (StateFlow): Acts as the reactive bridge. It holds the current state and automatically notifies all subscribers whenever a change occurs.
Observer (HomeScreen): Subscribes to the stream using collectAsState(). When a new state is emitted, it triggers a recomposition, ensuring the UI always reflects the latest data.
Key benefit: This decouples business logic from the UI, providing a reactive and lifecycle-aware architecture.

### Facade
<img width="741" height="201" alt="Facade" src="https://github.com/user-attachments/assets/42f550b7-5373-436f-b1db-fe75a9cb7cc8" />

We introduced TutorServiceFacade mainly to stop data access code from spreading across the ViewModels. Before that, every screen risked doing its own thing: one might hit Firebase, another might call the API directly, and another might read from local storage. With the facade in place, the ViewModels just request what they need (tutors, skills, majors) and move on. The facade is where the details live—like deciding whether cached data is good enough or whether a fresh fetch is needed, and translating raw responses into the models the UI expects. That keeps changes contained when we tweak endpoints, caching, or providers.
### Factory

<img width="1201" height="604" alt="Factory" src="https://github.com/user-attachments/assets/934e2ed4-3145-445d-879c-215aac9d2da4" />

For data access, we pair the Repository Pattern with a small factory so the rest of the app doesn’t care where the data comes from.

ViewModels only interact with ITutorRepository and ISkillRepository. A RepositoryFactory is responsible for returning the correct concrete repository. Right now, that means the factory provides the API-based implementations, but the same setup lets us switch to Firebase or a local store later without rewriting ViewModels.

In practice, this keeps dependencies low, keeps responsibilities separated, and makes it easier to expand the data layer as the project grows.

## Tactics

### Security Encapsulation (External Authentication Module)

<img width="739" height="219" alt="image" src="https://github.com/user-attachments/assets/5e3d5e6e-f2ca-4387-9d03-fc264b6f3f90" />

Rationale: This tactic delegates identity management and credential verification to a specialized external provider (Firebase Auth). The application acts as a client that consumes authentication tokens without managing sensitive password data directly.
Why we chose this tactic:
Reduced Attack Surface: Since credentials are not stored or processed locally, the risk of data breaches is significantly minimized.
Industry Standards: We leverage proven security protocols like OAuth (for Microsoft Login) and JWT, ensuring reliable and secure session management.
Managed Infrastructure: Utilizing a trusted third-party service guarantees high availability and compliance with global security standards, allowing the team to focus on core tutoring features.

# Implemented features

## Bussines features

- View details of tutoring sessions
- List tutors based on certain criteria (skills)
- Make reservation for a tutoring
- View tutor profile

## Requested features

- Recomendations of tutor by recent searchs
- Open the camera for the QR lecture (CAS feature)
- Login with microsoft (Authentication)
- Notification for upcoming session
- Limitation by hour

# Repositories Links
[Kotlin App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-KOTLIN](https://github.com/G45S4-ISIS3510-2026-1/G45-KOTLIN))
[Flutter App Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-FLUTTER](https://github.com/G45S4-ISIS3510-2026-1/G45-FLUTTER))
[Backend Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-BACKEND](https://github.com/G45S4-ISIS3510-2026-1/G45-BACKEND))
[Analytics Initial Repo](https://github.com/[G45S4-ISIS3510-2026-1/G45-Analytics](https://github.com/G45S4-ISIS3510-2026-1/G45-Analytics))

# Ethics Reflexion/Video:
[Video](https://www.youtube.com/watch?v=TceM0Jfe0b8)

# Flutter views

## Login

<img width="501" height="831" alt="image" src="https://github.com/user-attachments/assets/f81c14ee-4168-414d-b160-38d59c88b0aa" />

## Home page

<img width="499" height="829" alt="image" src="https://github.com/user-attachments/assets/8e5d31a2-db30-44c7-82d7-162cebb35ab0" />

## Reserve tutoring

<img width="498" height="700" alt="image" src="https://github.com/user-attachments/assets/3eab4cfe-5196-469b-8485-bdc1504bf17f" />

## Tutoring session detail

<img width="498" height="828" alt="image" src="https://github.com/user-attachments/assets/0d97545a-84eb-455a-91ed-dff85b801601" />

## Tutor catalog

<img width="497" height="831" alt="image" src="https://github.com/user-attachments/assets/029c8a45-5fe7-40bf-b62b-20cc7ce20039" />