# Business Questions

## BQ 1 
Which services and in which code sections are most crashes/bug reports presented? **(Type 1)** 

Rationale: Understanding where crashes and errors occur most frequently allows the team to prioritize fixes in the most critical parts of the application. This improves overall app stability, enhances user experience, and ensures development efforts are focused on high impact issues rather than minor or isolated bugs.

## BQ 2 
Has a recently/previously scheduled tutor changed his/her tariff within the last 24 hours? **(Type 2)**

Rationale:

## BQ 3 
Is the next scheduled session within the next 24 hours, giving us enough time to notify either the student or tutor about any novelty? **(Type 2)** 

Rationale:

## BQ 4
How many times/for how long has the user checked reviews of a professor before scheduling a session? **(Type 3)** 

Type
Type 3 – Analytics-driven behavioral question

Rationale
We want to see what people really do right before they book. More specifically: do reviews play a role in the decision, and does spending more time reading them make someone more likely to schedule a session?

Implementation: (Firebase Analytics)
To capture this, we track three events:

view_tutor_profile: fired when the user opens a tutor’s profile
time_spent_on_reviews: tracks how long the user is actively in the reviews section (not just sitting on the profile page)
schedule_session: fired when the user successfully books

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

## BQ 6
Which tutors/tutor profiles (faculty, subjects, skills, etc) have received the highest ratings and/or retention? **(Type 4)**

Rationale: The purpose of this question is to determine which tutor characteristics, including faculty affiliation, subject expertise, and specific skills, are associated with the highest student ratings and the strongest retention levels. Understanding these patterns allows the organization to identify which tutor profiles consistently generate better outcomes. With this insight, the business can focus recruitment and training efforts on the attributes that truly impact student satisfaction, improve the matching process between students and tutors, and strengthen long-term engagement. This contributes to higher service quality and more efficient resource allocation across the tutoring operation.

# Analytics pipeline

## BQ 1 

To address the business question, we implemented a module-based traceability approach. Instead of relying solely on the stack trace (which can sometimes be too generic), we inject a dynamic metadata field, current_service, into the application's global error context.

Each screen in the architecture (Auth, Home, Reservation) acts as a context provider. When the user enters a section, the AnalyticsManager updates this key within the Crashlytics execution context. This ensures that any exception, even unhandled ones, is automatically associated with the responsible service, enabling immediate root-cause analysis.

![BQ1analytics drawio](https://github.com/user-attachments/assets/63fab71d-c880-40b4-a9ea-68045e272d0c)



# Architectural Design

## Architecture Styles:

### Event Based + Call Return (Own Backend Interaction)
### DataFlow (Analytics Engine)

## Architectural Pattern (MVVM):

## Design Patterns:

### Repository

### DTO

### Singletons

### Observer

### Facade

## Tactics

### Security Encapsulation (External Authentication Module)

# Implemented features
