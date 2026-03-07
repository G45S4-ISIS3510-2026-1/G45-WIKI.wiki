# 1. Features contribution to out value proposition

## Basic Value Proposition of the Solution

Our tutoring application helps students quickly find the right tutor for their academic needs while making the tutoring process more efficient and trustworthy for both students and tutors.

### How do the smart features help generate value?

The smart feature analyzes the profiles a student has visited and their recent searches to recommend relevant tutors. This reduces the time students spend searching and increases the chances of finding a tutor that fits their needs, subjects, and preferences. By personalizing recommendations, the platform improves the user experience and makes the process of choosing a tutor faster and more effective.

### How do the Context-Aware System (CAS) features help generate value?

The application includes a QR-based system that confirms when a tutoring session begins. Each student has a unique QR code that the tutor scans using their camera at the start of the session. This context-aware feature verifies the presence of both participants in real time, ensuring that the tutoring session actually takes place. It adds reliability, transparency, and accountability to the tutoring process, preventing disputes and helping track completed sessions accurately.

# 2. UI/UX Components and Views
## 2.1 UI/UX Components Recap

The following are some of the components that constitute UI/UX we forsee for our tutoring app, as well as some example of how such components are present within the forseen views of the application

### Color Palette

In terms of color, we focused our palletes towards blueish tones with high contrast, tending to pastel tones for the light version while tending to more downgraded tones in the dark version. The reason for this blue-preference resides on our mission to offer  certain tranquility and serenity towards the user under the idea of ensuring them there is academic support out there (no rush, always there as a secondary support). Furtheremore, as seen with other platforms as "losestudiante.com" and Coursera, we find the color blue tightly close to inteligence/education, becoming a first pick for our pallete.

* LightMode Pallete:

<img width="1905" height="200" alt="lighmode pallete" src="https://github.com/user-attachments/assets/8da12edc-17f5-4557-8ef9-bd4d20126d2c" />

* DarkMode Pallete:

<img width="1912" height="200" alt="darkmodepallete" src="https://github.com/user-attachments/assets/88e9e3a0-c260-46ea-80e9-55efbe5d0177" />

* Views implementation Example:

| **Light Mode** | **Dark Mode** |
|---------------|---------------|
| <img width="296" height="781" alt="Home Light Mode" src="https://github.com/user-attachments/assets/fac1454c-eea3-4066-8442-5adc2502b0e1" /> | <img width="289" height="781" alt="Home Dark Mode" src="https://github.com/user-attachments/assets/65ef8f81-0aa3-4ebb-8116-5ec0da4353e5" /> |

Aditionally, we decided to outstand the presence of our University (with students being both tutors and tutorees) with a yellow components, being that such color is the most representative of the institution. Got to mention that, given the color theory/wheel, yellow become nearly complementary to the color blue, so the contrast between both results effective and visually pleasing.

<img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/e023c4c8-451f-456e-b380-8e803a6d1bc3" />

### Fonts

Following material design directives, the fonts used were divided for either titles, healines and/or displays (major size) or bodies and/or labels. Being that the first will be more noticebly, we decided to distinguish the academic profile of the app with a semi-formal, serif like font. The decorative strokes should evoke the imagery of studying with your own pencil and paper, but without making it to close to a messy, unreadable handwriting. With that in mind, we decided the font "Asul", fulfilled that purpose.

* Asul Font:

<img width="765" height="316" alt="asulfont" src="https://github.com/user-attachments/assets/52070b69-ef25-424c-abe7-4866e6ad6776" />

As for the body and small labels, we decided on a more pragmetic, sans-serif font. We gave no further thought on it, given it should limit it self to make larger quantities of text readable. With that in mind, we decided on Albert Sans:

* Albert Sans Font:

<img width="528" height="360" alt="Albert Sans Font" src="https://github.com/user-attachments/assets/b920da78-f26e-40eb-ba1a-4ee3e9c1ae7c" />

* View implementation example:

<img width="299" height="303" alt="image" src="https://github.com/user-attachments/assets/38d90f7c-4bf0-423a-b5f0-22b6ff13308c" />



### Icons

In terms of icons, we reduced their use mainly to the navigation bar, using common-use images found within the material design catalog of google.

* View example: navigation bar icons

<img width="411" height="67" alt="image" src="https://github.com/user-attachments/assets/959ea8ba-795b-4457-8395-ef283ccf7e03" />

However, we consider more precise elements like subject types could use more custom icons, possible present within their own registry of their backend representation.

* View example: Class preferences/subject icons

<img width="342" height="361" alt="image" src="https://github.com/user-attachments/assets/ca9bcb6e-b8b7-4b6d-951d-b3ff0a6a9556" />


### Images/Illustrations

Under the academic scenario and our search of functionality/convinience, we simplify the images or illustrations used to the users profile pic. Users are mainly worried on meeting and interacting with new students and/or tutors, so any other visual information besides the icons would reduce itself to plain decoration without further rationale.

* View example: Tutor profile/details

<img width="308" height="335" alt="image" src="https://github.com/user-attachments/assets/32248346-341b-4279-9351-183b8c0cde49" />


### Navigational Patterns

As mentioned before, we look forward on the implementation of a functional navigation bottom bar to connect the main or "parent views" of our application. The main views/pages would be the home page, the agenda, the notifications/alerts, and the account/personal profile. This due to its common use within mobile apps due to its accesible location, as well as because of the reduced number of major/parent views we can delegate most of the other views.

Nav Bar:

<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/ff297937-988c-4cab-8363-887c6ad740d6" />

Furthermore, some views are quite dependent following certain workflow, such as when finding a tutor to then check its profile and possible schedule a session. Because of cases like this, were many subviews or "child" views follow subsequently, we'll add upper back buttons turn back on such workflows when possible:

View example: Back button when entering the reservation gateway:

<img width="505" height="506" alt="image" src="https://github.com/user-attachments/assets/a4cd30a9-a464-435e-bd73-211ff5a1b4f5" />


## 2.2 App Views

---

### Login and First Configuration
| **Login** | **Preferencias de estudio** | **Configuración tutor** |
|-----------|-----------------------------|-------------------------|
| <img width="299" height="781" alt="Login Screen" src="https://github.com/user-attachments/assets/4b45b2f1-6143-4a46-908e-b15c8d585688" /> | <img width="299" height="781" alt="Preferencias de estudio" src="https://github.com/user-attachments/assets/42dc12b6-7ca7-425a-adca-0e8da3edec35" /> | <img width="226" height="781" alt="Configuración tutor" src="https://github.com/user-attachments/assets/7df84f83-4597-4085-99f4-3763e47b6b04" /> |
---

### Home Page

| **Light Mode** | **Dark Mode** |
|---------------|---------------|
| <img width="296" height="781" alt="Home Light Mode" src="https://github.com/user-attachments/assets/fac1454c-eea3-4066-8442-5adc2502b0e1" /> | <img width="289" height="781" alt="Home Dark Mode" src="https://github.com/user-attachments/assets/65ef8f81-0aa3-4ebb-8116-5ec0da4353e5" /> |

---

### Tutors Catalog and Profile

| Catalogo | Perfil Tutor |
|--------|--------|
| <img width="289" height="781" alt="Tutors Catalog" src="https://github.com/user-attachments/assets/44bdefe1-0c10-45e9-947b-9a3ea9050deb" /> | <img width="236" height="781" alt="Tutor Profile" src="https://github.com/user-attachments/assets/4c53ab93-b5a4-46d8-a364-4463a48fd4cd" /> |

---

### Reservation Gateway and Details

| Form Reserva | Body |
|--------|--------|
| <img width="300" height="781" alt="Reservation Gateway" src="https://github.com/user-attachments/assets/bbed69df-4669-49ff-aeef-fbf599ef7cb8" /> | <img width="300" height="781" alt="Reservation Details" src="https://github.com/user-attachments/assets/a853620e-e39e-4780-bee0-533282381f1c" /> |

---

### Tutoring Scheduling / Tutoree Agenda

| **Agenda** | **Disponibilidad** |
|------------|--------------------|
| <img width="300" height="781" alt="Tutoring Agenda" src="https://github.com/user-attachments/assets/427c11e5-0062-43e8-a757-d813a4247c84" /> | <img width="336" height="786" alt="Disponibilidad" src="https://github.com/user-attachments/assets/ff54deb5-50c3-48b4-99c8-137bb50a89e4" /> |


---

### Account Profile

<img width="291" height="781" alt="Account Profile" src="https://github.com/user-attachments/assets/00267aa6-2b70-429f-b3c1-f474cfd82b38" />

---

### Notifications

<img width="294" height="781" alt="Notifications" src="https://github.com/user-attachments/assets/6668e0cc-6186-415e-a5fc-70f2a321678b" />

---

### Complaints


<img width="299" height="781" alt="Complaints" src="https://github.com/user-attachments/assets/0c70ed83-6627-4d14-8e9e-4d58903ee05f" />

---

### Figma Mockups

Figma Design Link:  
https://www.figma.com/design/E6jtEOTQy1CvmOR5SL9ngU/Mockup-Tutoring?node-id=1-60&t=9I7fuiXyPd7MtMQx-1