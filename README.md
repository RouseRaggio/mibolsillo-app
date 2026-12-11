# MiBolsillo — App Android

App Android para llevar tus finanzas personales: registras ingresos y gastos, los organizas por categorías, ves reportes, detectas gastos desde los SMS del banco y le preguntas a **Bolsi**, un asistente con inteligencia artificial.

Proyecto del parcial final de COM29 (Diseño y Desarrollo de Aplicaciones para Dispositivos Móviles).

- **Backend:** https://github.com/RouseRaggio/mibolsillo-backend (Python + FastAPI + MySQL). La app no funciona sin él.
- **Manual de usuario:** [`Manual_de_usuario_MiBolsillo.pdf`](Manual_de_usuario_MiBolsillo.pdf)
- **Capturas:** carpeta [`capturas/`](capturas)

## Cuenta de prueba

| Correo | Contraseña |
|---|---|
| `roux@correo.com` | `MiBolsillo2026` |

La crea el script `seed.py` del backend, con movimientos de septiembre a diciembre de 2026, una meta y tres gastos detectados por SMS. También puedes crear tu propia cuenta desde la app.

## Módulos

| # | Módulo | Qué permite |
|---|---|---|
| 1 | Autenticación | Crear cuenta, iniciar sesión, recuperar contraseña y cerrar sesión |
| 2 | Panel principal (Inicio) | Ver saldo, ingresos y gastos del mes, avisos y movimientos recientes |
| 3 | Movimientos | Registrar, consultar, buscar, editar y eliminar ingresos y gastos |
| 4 | Categorías | Crear, editar y eliminar categorías de ingreso y de gasto |
| 5 | Reportes | Ingresos contra gastos y gastos por categoría, por semana, mes o año |
| 6 | Perfil | Editar datos, cambiar contraseña, notificaciones y modo oscuro |
| 7 | Lectura de SMS | Leer los SMS de compra del banco, administrar remitentes y confirmar gastos detectados |
| 8 | Asistente Bolsi | Preguntar por tus finanzas, registrar movimientos y metas conversando, deshacer |

## Cómo ejecutar

1. Arranca el backend siguiendo su README (MySQL, `python seed.py` y `uvicorn` en el puerto 8000).
2. Abre esta carpeta en una versión reciente de Android Studio (el proyecto usa Android Gradle Plugin 9.2 y Kotlin 2.2) y espera la sincronización de Gradle.
3. Ejecuta la app en un emulador con **Run** (Android 8.0 o superior; se probó en un Pixel 8 con API 36).
4. Inicia sesión con la cuenta de prueba.

### Conectar la app al backend

La dirección del backend está en `app/src/main/java/co/edu/iub/mibolsillo/di/NetworkModule.kt`, en la constante `BASE_URL`:

| Dónde corre la app | `BASE_URL` | Además |
|---|---|---|
| Emulador (por defecto) | `http://10.0.2.2:8000/` | Nada: `10.0.2.2` es el computador visto desde el emulador |
| Celular por cable USB | `http://localhost:8000/` | Ejecuta `adb reverse tcp:8000 tcp:8000` |
| Celular en el mismo Wi-Fi | `http://<IP del computador>:8000/` | Agrega esa IP en `app/src/main/res/xml/network_security_config.xml` |

`network_security_config.xml` permite HTTP sin cifrar solo hacia esas direcciones locales.

### Probar la lectura de SMS en el emulador

Activa la lectura en **Perfil → Lectura de SMS** y envía un SMS de prueba:

```powershell
adb emu sms send 891333 'Banco A le informa Compra por $85.400 en SUPERMERCADO CENTRAL 09/12/2026 12:41 T.Deb *4821'
```

```powershell
adb emu sms send 85432 'Billetera B: Pagaste $14.900 a APP DE TRANSPORTE el 09/12/2026 08:05. Tarjeta *1290'
```

```powershell
adb emu sms send 890706 'NEQUI: Pagaste 12.080,00 en TIENDAS ARA'
```

Los remitentes `891333` y `85432` vienen activos. Para el tercero, primero agrega `890706` en **+ Agregar o eliminar remitentes**.

## Arquitectura

El mismo esquema de capas trabajado en clase:

```
co.edu.iub.mibolsillo
├── domain/      model, repository (interfaces), usecase (operator fun invoke)
├── data/        remote (Retrofit), request/response, mapper, repository (Impl), local (sesión), sms
├── di/          NetworkModule, RepositoryModule, UseCaseModule, SmsModule (Hilt)
├── viewModel/   @HiltViewModel con uiState (mutableStateOf + private set)
├── ui/          screens, components, state (UiState), theme
└── navigation/  AppNavigation (NavHost + barra inferior)
```

Lo visto en clase: Jetpack Compose y Material3, Navigation Compose con argumentos, ViewModel con UiState, Retrofit con Gson y corrutinas (`suspend`), Hilt (`@HiltAndroidApp`, `@AndroidEntryPoint`, `@HiltViewModel`, `@Module`, `@Binds`, `@Provides`) y casos de uso.

### Qué es extra (no visto en clase) y para qué sirve

| Extra | Dónde | Para qué sirve |
|---|---|---|
| Permisos en tiempo de ejecución (`RECEIVE_SMS`, `READ_SMS`) con `rememberLauncherForActivityResult` | `ActivarSmsScreen` | Android exige que el usuario autorice leer SMS; si dice que no, la app sigue funcionando a mano |
| `BroadcastReceiver` (`SmsReceiver`) | `data/sms` | Android lo avisa cuando llega un SMS; así el gasto se detecta solo |
| `goAsync()` + corrutina en `Dispatchers.IO` | `SmsReceiver` | Da tiempo al receptor para enviar el gasto al servidor |
| `@EntryPoint` de Hilt | `SmsReceiver` | Le entrega al receptor los objetos de Hilt (sesión, casos de uso) |
| `ContentResolver` sobre `Telephony.Sms.Inbox` | `LectorSms` | Lee la bandeja de SMS de los últimos 30 días para importar compras viejas |
| Expresiones regulares (`Regex`) | `SmsParser` | Sacan del texto del SMS el monto, el comercio y la fecha |
| SHA-256 (`MessageDigest`) | `SmsParser.calcularHash` | Huella del SMS para no registrarlo dos veces |
| `statusBarsPadding` / `navigationBarsPadding` / `imePadding` | Pantallas de SMS y chat | Que las barras del teléfono y el teclado no tapen el contenido |
| `FlowRow` | `MovimientoFormScreen`, `RevisarGastoScreen` | Que los chips de categoría salten de renglón |
| `OkHttpClient` con `readTimeout(60 s)` | `di/NetworkModule.kt` | Retrofit espera 10 s por defecto; Bolsi puede tardar más |
| `LifecycleEventEffect(ON_RESUME)` | `ui/components/AlVolver.kt` | Recarga una pantalla cada vez que el usuario vuelve a ella |

**Privacidad:** el texto completo del SMS nunca sale del teléfono. Al servidor solo llegan el banco, el tipo, el monto, el comercio y la fecha.

## Limitaciones

- La sesión se guarda en memoria: al cerrar la app hay que iniciar sesión otra vez.
- Recuperar contraseña es simulado: confirma la solicitud pero no envía correo.
- Las fechas se toman de la hora del teléfono; el emulador suele estar en hora UTC.
