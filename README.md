# Práctica Firebase — Make It So (Android + Jetpack Compose)

Implementación y documentación del laboratorio [Cómo compilar una app para Android con Firebase y Jetpack Compose](https://firebase.google.com/codelabs/build-android-app-with-firebase-compose?hl=es-419#1).

## Entregables

- **Avance y hallazgos técnicos:** Ver [HALLAZGOS.md](./HALLAZGOS.md).
- **Código del laboratorio implementado:** Carpeta [`v1/start`](./v1/start) (con Authentication, Cloud Firestore en tiempo real, estadísticas agregadas, Remote Config, Performance Monitoring y Crashlytics).
- **Referencia oficial:** Carpeta [`v1/final`](./v1/final) y versión actualizada en [`v2`](./v2).

## Estructura del repositorio

- `v1/start/`: Proyecto del codelab completado (servicios de Firebase, `StatsScreen`, `ToolbarComposable`, `Task` con `@ServerTimestamp`, etc.).
- `v1/final/`: Código de referencia final del repositorio base.
- `v2/`: Segunda versión de la app de ejemplo (2025).
- `HALLAZGOS.md`: Reporte detallado del avance y hallazgos encontrados durante la práctica.

## Requisitos para compilar y ejecutar `v1/start`

1. Crear un proyecto en [Firebase Console](https://console.firebase.google.com/) y registrar la app con el ID de paquete `com.example.makeitso`.
2. Descargar `google-services.json` y colocarlo en `v1/start/app/google-services.json` (archivo ignorado en `.gitignore`).
3. Habilitar **Authentication** (Anónimo y Correo/Contraseña) y **Cloud Firestore**.
4. Crear el índice compuesto en Firestore para la colección `tasks` (`userId` y `createdAt`).
5. Abrir `v1/start` en Android Studio y ejecutar la variante `devDebug` en un emulador o dispositivo con API 21+.
