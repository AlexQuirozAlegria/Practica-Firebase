# Avance de la Práctica y Hallazgos Técnicos — Make It So (Firebase + Jetpack Compose)

**Codelab de referencia:** [Cómo compilar una app para Android con Firebase y Jetpack Compose](https://firebase.google.com/codelabs/build-android-app-with-firebase-compose?hl=es-419#1)  
**Proyecto:** `v1/start` (implementación completa del laboratorio dentro de la arquitectura MVVM + Hilt + Jetpack Compose)

---

## 1. Avance Realizado en el Código

Se completaron todas las integraciones pendientes del proyecto base (`v1/start`) para conectar la aplicación *Make It So* con los servicios de Firebase:

### 1.1 Firebase Authentication y Vinculación de Cuentas
- **`AccountServiceImpl.kt`**:
  - Se implementó `linkAccount(email, password)` generando credenciales con `EmailAuthProvider.getCredential(email, password)` y enlazándolas a la sesión actual mediante `auth.currentUser!!.linkWithCredential(credential).await()`.
  - La operación quedó instrumentada con Firebase Performance Monitoring usando la traza `linkAccount`.
  - La exposición reactiva del usuario (`currentUser: Flow<User>`) utiliza `callbackFlow` con `FirebaseAuth.AuthStateListener`.
- **`SignUpViewModel.kt`**:
  - Se completó `onSignUpClick` para ejecutar `accountService.linkAccount(email, password)` dentro de `launchCatching` y navegar de regreso a `SETTINGS_SCREEN` haciendo pop-up de `SIGN_UP_SCREEN`.
- **`SettingsViewModel.kt` y `SettingsScreen.kt`**:
  - Se reemplazó el estado estático (`SettingsUiState(isAnonymousAccount = true)`) por el flujo reactivo `accountService.currentUser.map { SettingsUiState(it.isAnonymous) }`, recolectado en Compose con `collectAsState`.

### 1.2 Cloud Firestore en Tiempo Real y Estadísticas Agregadas
- **`Task.kt`**:
  - Se agregó el campo `@ServerTimestamp val createdAt: Date = Date()` para registrar la marca de tiempo del servidor al crear cada tarea y permitir ordenamiento cronológico.
- **`StorageService.kt` y `StorageServiceImpl.kt`**:
  - Se implementó el flujo en tiempo real `tasks: Flow<List<Task>>` usando `auth.currentUser.flatMapLatest` sobre la colección `"tasks"`, filtrando por `userId`, ordenando descendentemente por `createdAt` (`Query.Direction.DESCENDING`) y deserializando con `.dataObjects()`.
  - Se implementaron tres consultas de agregación en servidor (`AggregateSource.SERVER` + `.count()`) para la pantalla de estadísticas:
    1. `getCompletedTasksCount()`: tareas completadas (`completed == true`).
    2. `getImportantCompletedTasksCount()`: tareas completadas con prioridad alta o marcadas con bandera (`Filter.and` + `Filter.or`).
    3. `getMediumHighTasksToCompleteCount()`: tareas pendientes (`completed == false`) con prioridad `Medium` o `High` (`whereIn`).
- **`TasksViewModel.kt` y `TasksScreen.kt`**:
  - Se conectó `tasks = storageService.tasks` y se recolectó con `collectAsStateWithLifecycle(emptyList())`.
  - Se actualizó `TasksScreenContent` y `ToolbarComposable.kt` (`ActionToolbar`) para soportar acción primaria (`ic_stats` → `StatsScreen`) y secundaria (`ic_settings` → `SettingsScreen`).
- **Nueva pantalla de estadísticas (`screens/stats/`)**:
  - Se crearon `StatsUiState.kt`, `StatsViewModel.kt`, `StatsScreen.kt`, el recurso `ic_stats.xml`, los textos en `strings.xml` y la ruta `STATS_SCREEN` en `MakeItSoRoutes.kt` y `MakeItSoApp.kt`.

### 1.3 Firebase Remote Config
- **`ConfigurationServiceImpl.kt`**:
  - Se implementó `fetchConfiguration()` ejecutando `remoteConfig.fetchAndActivate().await()` dentro de la traza `fetchConfig`.
  - Se conectó `isShowTaskEditButtonConfig` al valor remoto de la clave `"show_task_edit_button"` (`remoteConfig[SHOW_TASK_EDIT_BUTTON_KEY].asBoolean()`), usando `res/xml/remote_config_defaults.xml` como respaldo local.
- **`TasksViewModel.kt`**:
  - Se completó `loadTaskOptions()` leyendo `configurationService.isShowTaskEditButtonConfig` para mostrar u ocultar la opción de editar tarea en cada tarjeta.

### 1.4 Crashlytics y Performance Monitoring
- **`LogServiceImpl.kt` y `MakeItSoViewModel.kt`**:
  - Todos los ViewModels heredan `launchCatching`, que captura excepciones mediante `CoroutineExceptionHandler`, muestra mensajes amigables vía `SnackbarManager` y registra fallos no fatales con `Firebase.crashlytics.recordException(throwable)`.
- **`Performance.kt`**:
  - Las operaciones críticas (`saveTask`, `updateTask`, `linkAccount`, `fetchConfig`) utilizan el helper `trace(...)` de Firebase Performance.

---

## 2. Hallazgos Técnicos

1. **Índice compuesto requerido en Cloud Firestore:**
   - La consulta en `StorageServiceImpl.tasks` combina `.whereEqualTo("userId", user.id)` con `.orderBy("createdAt", Query.Direction.DESCENDING)`. Dado que filtra por un campo y ordena por otro distinto, Firestore requiere un **índice compuesto** en la colección `tasks` (`userId` + `createdAt`). Sin este índice, la consulta falla en tiempo de ejecución hasta crearlo desde la consola de Firebase (o mediante el enlace generado en Logcat).
   - De forma similar, las consultas agregadas con múltiples filtros (`getImportantCompletedTasksCount` y `getMediumHighTasksToCompleteCount`) pueden requerir índices compuestos adicionales en Firestore al ejecutarse contra el servidor.

2. **Continuidad de datos al convertir cuentas anónimas:**
   - La aplicación crea automáticamente una sesión anónima en `SplashViewModel` si `hasUser` es falso. Cuando el usuario decide registrarse en `SignUpScreen`, `linkWithCredential` convierte la cuenta anónima en una cuenta con correo/contraseña **conservando el mismo `uid`**, por lo que no se pierden las tareas creadas previamente.

3. **Ventaja de `AggregateSource.SERVER` en estadísticas:**
   - Usar `.count().get(AggregateSource.SERVER)` en `StatsViewModel` evita descargar todos los documentos de Firestore para contarlos en el cliente, reduciendo ancho de banda y consumo de lecturas. Como contraparte, depende de conexión a la red para devolver el conteo actualizado.

4. **Separación de capas con Hilt e interfaces de servicio:**
   - `FirebaseModule` y `ServiceModule` desacoplan `AccountService`, `StorageService`, `ConfigurationService` y `LogService` de los ViewModels. Esto permite que las pantallas Compose y los ViewModels no dependan directamente de los SDKs de Firebase.

5. **Configuración de `google-services.json` fuera del control de versiones y bloqueo en build:**
   - El archivo `.gitignore` excluye explícitamente `google-services.json` por buenas prácticas de seguridad.
   - El plugin `com.google.gms.google-services` en `v1/start/app/build.gradle.kts` exige la presencia de `v1/start/app/google-services.json` en la tarea `:app:processDevDebugGoogleServices`. Además, AGP 8.0.0 consulta la salida de esa tarea desde `:app:mapDevDebugSourceSetPaths`, por lo que sin `google-services.json` la compilación completa de Android no puede avanzar hasta contar con el archivo descargado de Firebase Console.

6. **Compatibilidad de entorno (JDK 17, Android Gradle Plugin y formato en Windows):**
   - **JDK requerido:** El proyecto usa Gradle `8.0.2` y `JavaVersion.VERSION_17`. Al ejecutar Gradle con el JBR embebido reciente de Android Studio (Java `25.0.2`), la configuración falla por versión de Java no soportada; al usar **JDK 17** (`ms-17.0.20.1`), Gradle configura correctamente e incluso instala automáticamente `Android SDK Build-Tools 30.0.3`.
   - **AGP 8.0.0 vs `compileSdk = 34`:** Gradle emite una advertencia indicando que AGP `8.0.0` fue probado hasta `compileSdk = 33`, mientras que el proyecto apunta a `34`.
   - **Formato `ktfmt` en Windows:** Las tareas `ktfmtCheckMain` / `ktfmtCheckAndroidTest` reportan diferencias en archivos clonados con terminaciones de línea CRLF en Windows (incluido código base preexistente como `TestFirebaseModule.kt`).

---

## 3. Pasos Pendientes en Firebase Console (para ejecución en emulador/dispositivo)

Para compilar el APK y probar la aplicación en vivo con una cuenta propia de Firebase:

1. Crear un proyecto en [Firebase Console](https://console.firebase.google.com/).
2. Registrar una app Android con `applicationId`: `com.example.makeitso`.
3. Descargar `google-services.json` y colocarlo en `v1/start/app/google-services.json`.
4. Habilitar **Authentication** → proveedores **Anónimo** y **Correo electrónico/contraseña**.
5. Crear la base de datos en **Cloud Firestore** (modo de prueba o reglas autenticadas por `request.auth.uid == resource.data.userId`).
6. Configurar el parámetro `show_task_edit_button` (booleano) en **Remote Config** si se desea alternar dinámicamente la opción de edición.
7. Abrir `v1/start` en Android Studio, ejecutar en un emulador/dispositivo (API 21+) y crear el índice compuesto en Firestore cuando Logcat lo solicite al listar/consultar tareas.
