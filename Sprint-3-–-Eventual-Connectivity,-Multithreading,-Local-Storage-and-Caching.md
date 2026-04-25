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
- `TutorViewModel`: si no hay conexión, carga tutores y recomendaciones desde cache local
- `SessionViewModel`: si no hay conexión, carga sesiones desde cache local
- `AuthViewModel`: si hay cache de usuario y no hay internet, permite entrar a la app sin sincronizar con el backend

---

## 3.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago
# 4. Multithreading
## 4.1 Flutter
### Diego
### Carlos
### Mateo
## 4.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago
# 5. Local Storage
# 5.1 Flutter
### Diego
### Carlos
### Mateo
# 5.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago
# 6. Caching Strategies/Structures
# 6.1 Flutter
### Diego
### Carlos
### Mateo
# 6.2 Kotlin
### Nicolas
### Juan Pablo
### Santiago