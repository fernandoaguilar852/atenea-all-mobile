# ATENEA POS: Publicación en App Store y Google Play

Respaldo del proceso de publicación. Estado a **2026-12-10**.

> **No guardar aquí contraseñas ni llaves.** Las contraseñas del keystore viven solo en
> `android/key.properties` (ignorado por git) y en el gestor de contraseñas de la empresa.

## 1. Identificadores

| Dato | Valor |
|---|---|
| Nombre en tienda | ATENEA POS |
| Android `applicationId` / iOS Bundle ID | `com.hidrasoft.atenea.pos` |
| Versión actual | `1.0.0+1` (en `pubspec.yaml`) |
| Apple Team ID (HIDRASOFT SAS) | `K2UDQJ88F9` |
| Renovación Apple Developer | 2027-12-09 (US$99/año) |
| Flutter | 3.41.9 (`~/development/flutter_nuevo`) |
| Xcode | 26.3 (`/Applications/Xcode-26.3.app`) |

El `applicationId` y el Bundle ID son permanentes una vez publicados: no cambiarlos.

## 2. Android (Google Play)

### Firma
- Llave de subida (upload key): `~/android-keys/atenea-pos-upload.jks`, alias `upload`, RSA 2048, validez hasta 2054.
- Datos de firma en `android/key.properties` (no versionado), con este formato:
  ```
  storePassword=...
  keyPassword=...
  keyAlias=upload
  storeFile=/Users/<usuario>/android-keys/atenea-pos-upload.jks
  ```
- `android/app/build.gradle.kts` firma `release` con esa llave. Si `key.properties` no existe, usa la llave de debug (para builds locales).
- Huella SHA-256 de la llave de subida:
  `28:B2:F3:CF:91:AA:51:74:A3:88:97:DF:86:88:22:FD:C6:4E:77:7C:59:55:3B:E2:6E:CC:5D:C4:97:51:DC:F2`
- Se usa **Play App Signing**: Google re-firma para los usuarios y la llave de subida solo identifica a la empresa.
- **Respaldar el `.jks` y su contraseña en dos lugares seguros.** Sin ellos no se pueden subir actualizaciones sin un trámite de restablecimiento con Google.

### Generar el paquete
```bash
flutter build appbundle --release
# Resultado: build/app/outputs/bundle/release/app-release.aab
```
Copia usada para subir: `~/android-releases/atenea-pos-1.0.0+1.aab`.

Verificar la firma (sin contraseña):
```bash
keytool -printcert -jarfile build/app/outputs/bundle/release/app-release.aab
```

### Permisos Android declarados
`INTERNET`, `USE_BIOMETRIC`, `USE_FINGERPRINT`, `RECORD_AUDIO` (dictado en el chat) y `queries` para `RecognitionService`.

## 3. iOS (App Store)

- `DEVELOPMENT_TEAM = K2UDQJ88F9` en `ios/Runner.xcodeproj/project.pbxproj`.
- App ID `com.hidrasoft.atenea.pos` registrado en el equipo HIDRASOFT SAS (Certificates, Identifiers & Profiles).
- El equipo necesita al menos un dispositivo registrado para generar perfiles de desarrollo (registrado a mano en Dispositivos).
- Mínimo de iOS actual: 13.0.

### Generar el paquete y subirlo
```bash
flutter build ipa --release
# Resultado: build/ios/ipa/*.ipa
```
Subir con la app **Transporter** (Mac App Store): arrastrar el `.ipa` y pulsar **Entregar**. Apple lo procesa en 5 a 30 minutos y aparece en TestFlight. Luego se elige en la ficha, sección **Build**.
Copia usada para subir: `~/ios-releases/atenea-pos-1.0.0+1.ipa`.

### Avisos conocidos al subir (no bloquean hoy)
- **90068:** deployment target 13.0. A partir de **abril de 2027** Apple exigirá iOS 15.0 o superior.
- **90725:** compilado con SDK iOS 26.2. En abril de 2027 se exigirá el SDK de iOS 27 (Xcode 27). Requiere actualizar macOS (el Mac actual con macOS 15.6.1 no pasa de Xcode 26.3).

### Permisos iOS declarados (`Info.plist`)
- `NSFaceIDUsageDescription`: autenticación rápida y segura.
- `NSMicrophoneUsageDescription` y `NSSpeechRecognitionUsageDescription`: dictado en el chat.
- `ITSAppUsesNonExemptEncryption = false`.

## 4. Textos de la ficha (español)

**Nombre (máx. 30):** `ATENEA POS`

**Subtítulo (máx. 30):** `Ventas y cotizaciones`

**Texto promocional (máx. 170):**
`Gestiona tu negocio desde el celular: registra ventas, genera cotizaciones en PDF, controla tu inventario y consulta reportes en tiempo real.`

**Descripción:**
```
ATENEA POS es la aplicación móvil de punto de venta para administrar tu negocio desde cualquier lugar.

QUÉ PUEDES HACER
• Ventas: consulta y gestiona las ventas de tu negocio.
• Cotizaciones: crea cotizaciones para tus clientes y compártelas en PDF.
• Productos e inventario: administra tu catálogo y registra movimientos de inventario.
• Alertas de stock: recibe avisos cuando un producto está por agotarse.
• Clientes: mantén organizada la información de tus clientes.
• Reportes: consulta indicadores y reportes de ventas, inventario, arqueo y costo-beneficio.
• Resoluciones: administra las resoluciones de facturación.
• Asistente con voz: haz consultas por chat, escribiendo o dictando con el micrófono.
• Acceso seguro: inicia sesión con tu usuario y, si lo activas, con Face ID o huella.

IMPORTANTE
Esta aplicación está pensada para negocios que ya cuentan con una cuenta ATENEA. Tu administrador te entrega las credenciales de acceso.

Soporte: comercial@hidrasoft.com.co · https://www.hidrasoft.com.co/
```

**Palabras clave (máx. 100):**
`punto de venta,POS,cotizaciones,inventario,ventas,clientes,reportes,stock,productos,caja`

**Categoría:** Negocios · **Clasificación por edades:** 4+

## 5. Privacidad de la app (borrador a verificar)

Estas son declaraciones legales: confirmarlas con quien conozca el backend antes de enviarlas.

- **Datos de contacto** (nombre, correo del usuario): se recogen, ligados a la cuenta, para funcionalidad. Sin rastreo.
- **Contenido del usuario** (productos, ventas, cotizaciones, mensajes del chat): se recoge, ligado a la cuenta, para funcionalidad.
- **Identificadores** (ID de usuario): se recoge, para funcionalidad.
- **Audio:** el micrófono solo se usa para dictar mensajes. La app no almacena la grabación, y la transcripción la hace el sistema del dispositivo.
- **Biometría:** Face ID y huella se validan en el dispositivo. La app no recibe esos datos.
- **Rastreo (tracking):** No, si no se usa analítica ni publicidad de terceros.
- La app no permite crear cuentas desde el móvil (las entrega el administrador), así que no aplica el requisito de eliminación de cuenta dentro de la app.

## 6. Pendientes para enviar a revisión

- [ ] URL de **política de privacidad** y de **soporte**.
- [ ] **Cuenta demo** con rol ADMIN para el revisor (no escribir la contraseña en este archivo).
- [ ] Capturas de pantalla de iPhone (tamaños que pida App Store Connect) y de Android.
- [ ] Crear la app en **Play Console**, subir el `.aab`, ficha, seguridad de los datos y clasificación de contenido.
- [ ] Agregar el build `1.0.0 (1)` a la versión 1.0 en App Store Connect y enviar a revisión.
- [ ] Antes de abril de 2027: deployment target 15.0 y compilar con Xcode 27.
- [ ] Cambiar la contraseña del keystore de subida (quedó expuesta en una conversación de trabajo): `keytool -storepasswd -keystore ~/android-keys/atenea-pos-upload.jks`.
