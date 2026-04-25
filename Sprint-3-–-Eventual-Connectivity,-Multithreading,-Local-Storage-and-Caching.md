# 1. Bussiness Questions Implemented
# 2. Features Implementes (SPRINT 2 + SPRINT 3)
## 2.1 Flutter

### Mateo (a.jurado) - Flujo para volverse tutor

Implementación del flujo completo para que un usuario estudiante pueda convertirse en tutor dentro de la aplicación.

**Pantalla BecomeTutor:**
- Selector de carrera con autocompletado
- Selector de skills por carrera (dropdown conectado al backend)
- Selector de disponibilidad semanal con día y hora, convertido a ISO 8601 para el backend
- Input de precio por sesión
- Validaciones de formulario con mensajes de error al usuario

**Arquitectura MVVM:**
- `BecomeTutorViewModel` maneja todo el estado del formulario
- `UserRepository` realiza tres llamadas secuenciales al backend: activar modo tutor, actualizar skills y actualizar disponibilidad
- La vista es reactiva al estado del ViewModel via `Provider`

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


# 3. Eventual Connectivity
## 3.1 Flutter
### Diego
### Carlos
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
### Juan Pablo
### Santiago
* **Estrategia:** **Online First (Network Falling back to Cache).**
* **Descripción:** La aplicación prioriza la obtención de datos del perfil y sesión desde el backend en Render. Si el `NetworkMonitor` detecta falta de conectividad o si la solicitud al backend falla, la app realiza un "fallback" automático hacia la base de datos local (**Room**). 
* **Escenario gestionado:** Si un estudiante inicia sesión y luego pierde la conexión, puede seguir viendo su información de perfil y estado de cuenta gracias a que las credenciales y el DTO de usuario quedaron persistidos en el `AuthHolder` y la base de datos local.
# 4. Multithreading
## 4.1 Flutter
### Diego
### Carlos
### Mateo

Implementación de multithreading usando Dart Isolates en el `ConnectionService`.

**Isolate de verificación de conexión:**
- Se lanza un `Isolate` independiente al inicializar el servicio
- El isolate corre en un hilo separado y verifica la conexión cada 10 segundos usando `InternetConnection().hasInternetAccess`
- Se comunica con el hilo principal via `SendPort` y `ReceivePort`
- El hilo principal recibe el resultado y actualiza el estado sin bloquear la UI
- Método `stopIsolate()` para liberar recursos cuando sea necesario

## 4.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago

* **Estrategia:** **Coroutines con Dispatchers.IO.**
* **Descripción:** Para evitar el bloqueo del hilo principal (Main Thread) y garantizar una UI fluida, todas las operaciones de lectura y escritura en la base de datos de Room y las llamadas a la API de Firebase/Render se ejecutan en hilos de fondo.
* **Implementación:** Se utiliza `viewModelScope.launch(Dispatchers.IO)` en el flujo de autenticación y guardado de perfil, asegurando que el procesamiento de datos pesados no afecte la experiencia del usuario.
# 5. Local Storage
# 5.1 Flutter
### Diego
### Carlos
### Mateo
Implementación de almacenamiento local usando `SharedPreferences`.

**Datos almacenados:**
- Usuario autenticado: guardado en cache tras login y sincronización con backend
- Sesiones del estudiante y del tutor: guardadas tras cada fetch exitoso
- Tutores del catálogo: guardados tras cada carga exitosa
- Tutores recomendados: guardados tras cada fetch exitoso
- Historial de tutores vistos (`RecentViewedService`): persiste entre sesiones para el sistema de recomendaciones

**Estrategia:**
- Escritura: cada vez que el backend responde exitosamente
- Lectura: cuando no hay conexión o el backend falla

# 5.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago
* **Estrategia:** **Local Storage con Room (SQLite) y Serialización JSON.**
* **Descripción:** Se implementó una base de datos local estructurada (`AuthDatabase`) que funciona como soporte de persistencia para el perfil del usuario y la sesión activa. Esta capa garantiza que la información crítica del estudiante esté disponible de forma inmediata, eliminando la dependencia absoluta de latencia de red en cada inicio de sesión.
* **Detalle Técnico:** Para superar las limitaciones de SQLite con tipos de datos no primitivos (como las habilidades del tutor o metadatos de Firebase), se desarrollaron **TypeConverters** personalizados utilizando la librería **Gson**. 
* **Funcionamiento:** Este mecanismo permite la serialización de objetos complejos a cadenas de texto JSON para su almacenamiento físico y su posterior deserialización a objetos de Kotlin al ser consultados. La arquitectura asegura la integridad de los datos mediante el uso de **Data Transfer Objects (DTOs)**, permitiendo que la aplicación reconstruya el estado del usuario localmente con una precisión idéntica a la respuesta del servidor en Render.
# 6. Caching Strategies/Structures
# 6.1 Flutter
### Diego
### Carlos
### Mateo
Implementación de estrategia de cache en RAM y en disco.

**Cache en RAM:**
- `TutorViewModel` mantiene la lista de tutores y recomendados en memoria mientras la app está activa
- `SessionViewModel` mantiene las sesiones del estudiante y tutor en memoria
- `AuthViewModel` mantiene el usuario actual en `userCache` para acceso inmediato sin leer disco
- `RecentViewedService` mantiene los IDs de tutores vistos en RAM y los sincroniza con `SharedPreferences`

**Cache en disco (SharedPreferences):**
- Patrón cache-aside: se lee del backend, se guarda en disco, se sirve desde disco si no hay red
- Control de duplicados en recomendaciones con `lastLoadedIds` para evitar llamadas innecesarias al backend
- Windowing nativo con `SliverList` para no mantener todos los widgets en memoria simultáneamente
# 6.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago

* **Estrategia:** **Disk & Memory Caching con Coil.**
* **Descripción:** Para la gestión de imágenes (como las foto de los tutores obtenidas desde el back), se implementó la librería **Coil**.
* **Funcionamiento:** Coil gestiona automáticamente un caché de memoria para acceso instantáneo y un caché de disco persistente. Si el usuario cierra la app y la abre sin internet, la foto de perfil sigue siendo visible porque se recupera directamente del almacenamiento interno, mejorando la percepción de calidad y robustez.


# Ethics Video:
https://www.youtube.com/watch?v=FChNZF0N7nE