# ⏰ Alarma Inteligente - Despiértate

## Descripción
Alarma inteligente para celular que **solo se apaga cuando detecta que te has levantado de la cama** usando la cámara del dispositivo. No más dormirse con el botón de posponer.

## Características
- 📷 **Detección por cámara**: Analiza movimiento para detectar cuando te levantas
- 🔔 **4 tonos incluidos**: Trompeta, Pájaros, Electrónico, Tranquilo
- 📁 **Tono personalizado**: Sube tu propio MP3/WAV
- 🔊 **Control de volumen**
- ⏰ **Posponer**: 5 minutos extra si lo necesitas
- 📱 **Optimizado para celular**: Interfaz táctil y responsive

## Permisos requeridos
- 📷 **Cámara**: Para detectar cuando te levantas de la cama
- 🎵 **Audio**: Para reproducir el tono de alarma (archivos locales)

## Archivos incluidos
- `index.html` - Aplicación completa (HTML + CSS + JS + sonidos generados)
- `manifest.json` - Configuración PWA
- `icon-192.png` / `icon-512.png` - Iconos
- `README.txt` - Este archivo

## Cómo convertir a APK

### Opción 1: Website2APK Builder (Recomendado - Más fácil)
1. Descarga Website2APK Builder desde: https://websitetoapk.com
2. Instálalo en tu PC (Windows)
3. Abre el programa y selecciona "Local HTML Website"
4. Elige la carpeta donde descomprimiste estos archivos
5. Configura:
   - App Name: "Alarma Inteligente"
   - Package Name: "com.tuusuario.smartalarm"
   - App Version: "1.0"
   - Icon: selecciona `icon-512.png`
   - Permissions: marca "Camera" y "Storage"
6. Toca "Build APK"
7. Transfiere el APK a tu celular (por USB, Bluetooth, WhatsApp, etc.)
8. En tu celular, toca el APK para instalarlo
9. Si pide "Origen desconocido", ve a Configuración > Seguridad > Fuentes desconocidas y actívalo

### Opción 2: PWA Builder (Online)
1. Ve a https://www.pwabuilder.com
2. Sube los archivos a un hosting gratuito (GitHub Pages, Netlify, Vercel)
3. Pega la URL en PWA Builder
4. Descarga el paquete Android (APK)

### Opción 3: Android Studio (Profesional)
1. Crea un nuevo proyecto "Empty Views Activity"
2. En `res/layout/activity_main.xml` añade un WebView que ocupe toda la pantalla
3. En `MainActivity.java` carga el HTML local:
   ```java
   WebView webView = findViewById(R.id.webview);
   webView.getSettings().setJavaScriptEnabled(true);
   webView.getSettings().setMediaPlaybackRequiresUserGesture(false);
   webView.loadUrl("file:///android_asset/index.html");
   ```
4. En `AndroidManifest.xml` añade permisos:
   ```xml
   <uses-permission android:name="android.permission.CAMERA" />
   <uses-permission android:name="android.permission.INTERNET" />
   ```
5. Copia `index.html` a `app/src/main/assets/`
6. Build → Generate Signed APK

## Cómo usar

### Opción rápida (sin APK)
1. Copia los archivos a tu celular
2. Abre `index.html` en Chrome/Samsung Internet
3. Concede permisos de cámara cuando los pida
4. Configura la hora, elige tono, activa la alarma
5. Para instalar como app: Menú (⋮) → "Añadir a pantalla de inicio"

## Cómo funciona la detección
1. Cuando suena la alarma, la cámara se activa automáticamente
2. Analiza el movimiento en tiempo real comparando frames
3. Detecta un patrón de "levantarse" (movimiento sostenido en la parte superior del cuadro)
4. Solo cuando confirma que hay una persona de pie, apaga la alarma
5. Si no te levantas, sigue sonando cada 2.5 segundos

## Notas importantes
- Coloca el celular apuntando hacia tu cama para mejor detección
- La app necesita estar abierta o en primer plano para funcionar
- En Android, permite que Chrome use la cámara en Configuración > Apps > Chrome > Permisos
- Los sonidos se generan con Web Audio API (no requieren archivos externos)
- Si la cámara no detecta movimiento, usa el botón "Posponer" para 5 min más
