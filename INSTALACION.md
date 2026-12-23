# Essence Reservas · Instalación

## 1. Google Sheet y código
1. Entra con la **misma cuenta de Google que edita los dos calendarios**. Crea un Sheet nuevo en blanco: "Essence Reservas Web".
2. Extensiones → Apps Script. Borra lo que haya en `Código.gs` y pega el de `apps-script/Código.gs`.
3. ⚙️ Configuración del proyecto → marca **Mostrar el archivo de manifiesto "appsscript.json"**. Vuelve al editor, abre `appsscript.json`, reemplázalo por el incluido y guarda.
4. Elige la función `instalar` → Ejecutar → acepta los permisos (Configuración avanzada → Ir al proyecto).
5. En el registro debe salir ✅ en los dos calendarios. **Copia el PIN del admin.**

## 2. Llaves (⚙️ Configuración del proyecto → Propiedades del script)
Reemplaza la palabra PENDIENTE en cada una:

| Propiedad | De dónde sale |
|---|---|
| GEMINI_API_KEY | aistudio.google.com → Get API key → Create API key |
| ONESIGNAL_REST_KEY | OneSignal → Settings → Keys & IDs → App API Key |
| INTERNA_TOKEN | La clave de acceso de tu app interna (opcional: activa "Manicuristas por día") |
| ADMIN_PIN | Ya viene creado; cámbialo si quieres (usa 6 dígitos o más) |

## 3. Implementar
1. Implementar → Nueva implementación → tipo **Aplicación web**.
2. Ejecutar como: **Yo**. Acceso: **Cualquier usuario**. Implementar.
3. Copia la URL que termina en `/exec`.

Al cambiar el código después: Implementar → Administrar implementaciones → ✏️ → Versión: **Nueva versión**. Así la URL no cambia.

## 4. GitHub Pages
1. Abre `config.js` y pega la URL `/exec`.
2. Crea el repositorio **público** `essence-reservas` y sube a la raíz: `index.html`, `admin.html`, `config.js`, `manifest.json`, `icon-192.png`, `icon-512.png`. No subas la carpeta `apps-script`.
3. Settings → Pages → Branch: `main`, carpeta `/ (root)` → Save.
4. Clientas: `https://agenciammedia-debug.github.io/essence-reservas/`
   Admin: `https://agenciammedia-debug.github.io/essence-reservas/admin.html`

## 5. Configurar en el admin (en este orden)
1. **Salón**: pega el enlace del Sheet interno e importa manicuristas y servicios. Llena WhatsApp, Instagram y direcciones. Guarda (también registra la dirección del admin para los avisos).
2. **Manicuristas**: sede, días, horas y activar.
3. **Servicios**: duración, precio y visible. Completa Pack Básico y Pack Premium.
4. **Horarios** y **Bloqueos**. Vienen con 9:00 a 22:00 de lunes a sábado; ajústalo.
5. **Clientas** → Actualizar desde el calendario (carga el historial de 2 años).
6. **Adelanto**: titular, números y activar.
7. **Salón** → Probar conexiones (envía un aviso real al personal).

## 6. Probar
1. Reserva como clienta nueva y mira el evento en Google Calendar y en la app interna.
2. Repite con el mismo celular y "Sí, es mi primera vez": no debe mostrar los packs.
3. Con el adelanto activo, sube una captura real de S/ 10 (se confirma) y luego la misma captura otra vez (queda por revisar: nº de operación repetido).
4. Borra las citas de prueba desde el calendario.

## 7. Opcional: que la app interna refresque al instante
Agrega en el `doGet` del Apps Script interno una acción `invalidar` que reciba `sede` y `fecha` y ejecute **la misma línea que ya usa `crearCita` para limpiar la caché y subir la versión de ese día**. Vuelve a implementarlo y activa "Refrescar su caché al instante" en Admin → Salón.
