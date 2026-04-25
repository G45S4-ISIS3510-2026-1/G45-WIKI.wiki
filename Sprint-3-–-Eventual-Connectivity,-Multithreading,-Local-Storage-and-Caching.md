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