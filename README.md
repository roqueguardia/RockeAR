# Rock BA 🤘

App Android (Kotlin + Jetpack Compose) con la agenda de eventos de rock en Buenos Aires.
Sin registro ni login. Estética oscura con tarjetas grandes, inspirada en Bombo.

## Qué hace
- Lista de eventos agrupados por día, con selector horizontal de fechas (Hoy, Mañana, Sáb 28…).
- Filtro por precio: **Todos / Gratis / Pagos**.
- Cada evento muestra **hora de inicio**, **hora de fin** (o "a confirmar") y **valor de la entrada**.
- **Google Maps dentro de la app**: vista previa en el detalle + mapa completo con todos los
  eventos del día elegido (violeta = pago, rosa = gratis). Tocar el globito abre el evento.
- Botón "mi ubicación" (pide el permiso solo si lo tocás).
- Si un evento no tiene coordenadas, se ubica por dirección con el geocoder del teléfono (gratis).
- Caché: si no hay internet muestra los últimos eventos descargados.
- Peso estimado del APK release: **6–9 MB** (el build de GitHub falla si pasa los 50 MB).

## 1. Clave de Google Maps (obligatoria para el mapa)
1. Entrá a https://console.cloud.google.com → creá un proyecto.
2. "APIs y servicios" → habilitá **Maps SDK for Android**. Google pide asociar una cuenta de
   facturación, pero la carga de mapas en apps móviles no tiene costo.
3. "Credenciales" → "Crear clave de API". Recomendado: restringila a apps Android con el
   paquete `ar.rockba`.

## 2. De dónde salen los eventos
No existe una API pública única con *todos* los recitales de rock de Buenos Aires (Bombo,
Passline, Alpogo, etc. no ofrecen API abierta). La app junta dos fuentes:

- **FEED_URL (recomendada):** un JSON propio con el formato de `eventos-ejemplo.json`.
  Podés alojarlo gratis en GitHub (archivo en un repo → botón "Raw" → copiar URL) y
  actualizarlo vos, o generarlo con un script. Los usuarios lo leen sin registrarse.
- **TM_API_KEY (opcional):** clave gratuita de https://developer.ticketmaster.com.
  La app pide eventos de rock en Buenos Aires (`countryCode=AR`). La cobertura de
  Ticketmaster en Argentina es parcial.

Sin ninguna fuente configurada la app muestra **datos de ejemplo** (bandas ficticias).

Campos del feed: `title` y `start` obligatorios; el resto opcional. Fechas en formato
`AAAA-MM-DDTHH:MM`, hora de Buenos Aires. Si falta `end`, la app muestra "Fin a confirmar".

## 3. Compilar

### Opción A: sin computadora potente (GitHub Actions)
1. Subí esta carpeta a un repo de GitHub.
2. Repo → Settings → Secrets and variables → Actions → agregá `MAPS_API_KEY`
   (y si querés `FEED_URL`, `TM_API_KEY`).
3. Pestaña **Actions** → "Compilar APK" → Run workflow.
4. Al terminar, descargá el artefacto `rock-ba-apk`, descomprimilo e instalá el `.apk`
   en el celular (permití "instalar apps de origen desconocido").

### Opción B: Android Studio
1. Abrí la carpeta con Android Studio (Ladybug o más nuevo).
2. Copiá `local.properties.example` a `local.properties` y completá las claves.
3. Run ▶ para probar en el celular, o Build → Build APK(s).

## Estructura
```
app/src/main/java/ar/rockba/
  data/Event.kt            modelo + filtro de precio
  data/EventRepository.kt  feed JSON, Ticketmaster, caché, geocoding
  data/DemoData.kt         eventos de ejemplo
  EventsViewModel.kt       estado y filtros
  ui/HomeScreen.kt         lista, selector de días y precios
  ui/DetailScreen.kt       detalle con mapa embebido
  ui/MapScreen.kt          mapa completo dentro de la app
  ui/Components.kt, Theme.kt, Formats.kt
```
