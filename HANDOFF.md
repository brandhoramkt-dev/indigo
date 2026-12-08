# Handoff Técnico — Indigo Coffee Hub

## 1. Descripción General del Proyecto
Aplicación web para **Indigo Coffee Hub** (cafetería de especialidad y espacio de coworking en La Paz, Bolivia — Calle 18 de Calacoto, San Miguel). Incluye:
- Landing pública con carta interactiva, carrito de compras con cálculo de extras y pago por QR, reserva de espacios de coworking, blog/sección *Cultura* con soporte Markdown y SEO, horarios dinámicos, mapa embebido, páginas legales y botón flotante de WhatsApp.
- Asistente virtual de café (**Indigo Matchmaker**) y traducción automática de contenido dinámico (ES → EN) usando Gemini.
- Panel administrativo privado (`/admin/*`) protegido con Google Sign-In y lista blanca en Firestore.

- **Repositorio:** `https://github.com/brandhoramkt-dev/indigo.git` (rama principal: `main`)
- **Producción actual:** Cloudflare Pages (`https://indigo-4x3.pages.dev`, con SPA routing en [`public/_redirects`](public/_redirects))
- **Proyecto Firebase:** `indigweb` (configurado en [`.firebaserc`](.firebaserc) y [`firebase-applet-config.json`](firebase-applet-config.json))

---

## 2. Stack Tecnológico
Definido en [`package.json`](package.json):
- **Frontend:** React `19.0.1`, TypeScript `~5.8.2`, Vite `6.2.3`, `react-router-dom` `7.14.2`
- **Estilos y UI:** Tailwind CSS `4.1.14` (`@tailwindcss/vite`), `lucide-react`, `motion`
- **Backend / BaaS:** Firebase `12.12.1` (Authentication con Google + Cloud Firestore)
- **IA:** `@google/genai` `1.29.0` (modelo `gemini-2.5-flash`)
- **i18n:** `i18next`, `react-i18next`, `i18next-browser-languagedetector` ([`src/i18n.ts`](src/i18n.ts))
- **Contenido / SEO:** `react-markdown`, `remark-gfm`, `@uiw/react-md-editor`, `react-helmet-async`

### Comandos locales
```bash
npm install
npm run dev     # Vite en http://localhost:3000
npm run lint    # Verificación de tipos (tsc --noEmit)
npm run build   # Build de producción en /dist
npx firebase-tools deploy --only firestore:rules  # Desplegar reglas de Firestore
```

---

## 3. Estructura del Código y Rutas

### Rutas ([`src/App.tsx`](src/App.tsx))
- **Públicas:**
  - `/` → [`src/pages/Home.tsx`](src/pages/Home.tsx)
  - `/cultura/:slug` → [`src/pages/BlogPostView.tsx`](src/pages/BlogPostView.tsx)
  - `/privacidad` → [`src/pages/Privacy.tsx`](src/pages/Privacy.tsx)
  - `/terminos` → [`src/pages/Terms.tsx`](src/pages/Terms.tsx)
  - `/login` → [`src/pages/Login.tsx`](src/pages/Login.tsx)
- **Protegidas (`ProtectedRoute` en `/admin/*`):** ([`src/pages/AdminDashboard.tsx`](src/pages/AdminDashboard.tsx))
  - `/admin/dashboard` — Resumen operativo (reservas totales/hoy, productos, admins, estado local abierto/cerrado, pedidos online activos/pausados y horarios)
  - `/admin/products` — [`src/pages/admin/ProductManager.tsx`](src/pages/admin/ProductManager.tsx)
  - `/admin/blog` — [`src/pages/admin/BlogManager.tsx`](src/pages/admin/BlogManager.tsx)
  - `/admin/promo` — [`src/pages/admin/PromoManager.tsx`](src/pages/admin/PromoManager.tsx)
  - `/admin/menu-options` — [`src/pages/admin/MenuOptionsManager.tsx`](src/pages/admin/MenuOptionsManager.tsx)
  - `/admin/reservations` — [`src/pages/admin/ReservationViewer.tsx`](src/pages/admin/ReservationViewer.tsx)
  - `/admin/team` — [`src/pages/admin/TeamManager.tsx`](src/pages/admin/TeamManager.tsx)

### Módulos clave
- [`src/lib/firebase.ts`](src/lib/firebase.ts): inicialización de Firebase App, Auth y Firestore.
- [`src/lib/AuthContext.tsx`](src/lib/AuthContext.tsx): login con Google (`popup` y `redirect`) y verificación de rol admin contra Firestore.
- [`src/lib/hooks.ts`](src/lib/hooks.ts): hook `useFirestoreCollection` en tiempo real (`onSnapshot`).
- [`src/lib/pricing.ts`](src/lib/pricing.ts): cálculo de precios unitarios, extras y totales del carrito.
- [`src/lib/gemini.ts`](src/lib/gemini.ts): cliente `@google/genai` y system prompt del barista virtual.
- [`src/lib/translator.ts`](src/lib/translator.ts): traducción dinámica de productos/promos/blog con caché e invalidación en `localStorage` (`indigo_translations_*`).
- [`src/types.ts`](src/types.ts): interfaces `Product`, `BlogPost`, `Reservation`, `Admin`, `CartItem`.

---

## 4. Modelo de Datos en Firestore y Reglas
Definido en [`firestore.rules`](firestore.rules):
- **`products`**: catálogo del menú (`read: public`, `write: admin`).
- **`blogPosts`**: artículos de Cultura (`read: public`, `write: admin`).
- **`reservations`**: reservas de coworking (`create: public`, `read/update/delete: admin`).
- **`admins`**: lista blanca donde el ID del documento es el email en minúsculas (`read: signedIn`, `write: admin`). El correo `brandhoramkt@gmail.com` tiene acceso hardcoded como admin principal en reglas y en `AuthContext`.
- **`settings`**: configuración global (`read: public`, `write: admin`), con tres documentos:
  - `settings/store`: `{ isOpen, ordersEnabled, schedule: { weekdays, saturday, sunday } }`
  - `settings/promo`: `{ title, text, imageUrl, isActive, updatedAt }`
  - `settings/menuOptions`: `{ milks: string[], essences: string[] }`

---

## 5. Problemas Críticos y Prioridades para Revisión

### Prioridad 1 — Seguridad / Incidente Activo: API Key de Gemini expuesta en el cliente
- **Situación actual:** [`vite.config.ts`](vite.config.ts#L10-L12) inyecta `process.env.GEMINI_API_KEY` en el bundle público del navegador, y tanto [`src/components/CoffeeMatchmaker.tsx`](src/components/CoffeeMatchmaker.tsx) como [`src/lib/translator.ts`](src/lib/translator.ts) llaman a Gemini directo desde el frontend.
- **Impacto:** Google Cloud detectó la clave `AQ.Ab8RN6...` (proyecto `gen-lang-client-0492526573`) dentro del JS compilado en Cloudflare Pages (`assets/index-*.js`) y notificó su eliminación automática. Cuando se revoque, dejarán de funcionar el chat Matchmaker y la traducción automática.
- **Qué hacer:**
  1. Crear un proxy server-side (por ejemplo, **Cloudflare Pages Functions** en `/functions/api/gemini.ts` o Cloud Functions) que reciba las peticiones del frontend y consuma Gemini del lado del servidor.
  2. Eliminar `'process.env.GEMINI_API_KEY'` del `define` de [`vite.config.ts`](vite.config.ts) y quitar `@google/genai` del bundle del cliente.
  3. Añadir rate limiting / validación de origen y tamaño de payload en la función proxy.
  4. Rotar la clave de Gemini y configurarla **solo** como variable secreta de entorno en el backend/Cloudflare Functions.

### Prioridad 2 — Endurecer `firestore.rules` y corregir Auth
- **Validaciones desconectadas:** En [`firestore.rules`](firestore.rules#L57-L77) existen los helpers `isValidProduct`, `isValidBlogPost` e `isValidReservation`, pero **no se están llamando** en las reglas `match`. Especialmente `reservations` tiene `allow create: if true;` sin validar campos ni límites.
- **Exposición de lista de admins:** `match /admins/{adminEmail}` tiene `allow read: if isSignedIn();`, lo que permite que cualquier usuario logueado con Google lea los correos de todos los socios. Conviene restringirlo a que cada usuario pueda hacer `get` solo de su propio email o solo `isAdmin()`.
- **Normalización de email en cliente:** En [`src/lib/AuthContext.tsx`](src/lib/AuthContext.tsx#L50), se consulta `doc(db, "admins", user.email)` sin `.toLowerCase()`, mientras que [`src/pages/admin/TeamManager.tsx`](src/pages/admin/TeamManager.tsx#L35) y [`firestore.rules`](firestore.rules#L14) sí usan minúsculas. Normalizar con `user.email.toLowerCase()`.
- **Verificar despliegue de reglas:** Confirmar que `firestore.rules` esté desplegado en el proyecto `indigweb` si aparecen errores de permisos en el panel admin.

### Prioridad 3 — Limpieza técnica, Rendimiento y Bugfixes
- **Test de conexión innecesario:** [`src/lib/firebase.ts`](src/lib/firebase.ts#L10-L18) ejecuta `getDocFromServer(doc(db, "test", "connection"))` al cargar la app, pero `firestore.rules` niega toda lectura en `/test/*`, generando una petición fallida por permisos en cada carga.
- **Tamaño del bundle (~1.19 MB JS):** El build de Vite compila toda la app (incluido `/admin` con `@uiw/react-md-editor` y Firebase) en un solo chunk. Conviene aplicar `React.lazy()` + `Suspense` para las rutas de `/admin`, `/privacidad`, `/terminos` y `/cultura/:slug`.
- **Dependencias sin uso / residuales:** Auditar y remover paquetes en [`package.json`](package.json) que no se usen en el build actual (ej. `express`, `papaparse`, `next-remove-imports`) y archivos heredados de plantilla ([`metadata.json`](metadata.json), [`DRAFT_firestore.rules`](DRAFT_firestore.rules), [`firebase-blueprint.json`](firebase-blueprint.json)).
- **Errores técnicos visibles en chat:** [`src/components/CoffeeMatchmaker.tsx`](src/components/CoffeeMatchmaker.tsx#L82) muestra `[Detalle técnico: ${errorMessage}]` directo al cliente final; conviene ocultarlo en producción y mostrar un mensaje amigable.

### Prioridad 4 — Mejoras Funcionales Recomendadas
- **Precios de extras dinámicos:** [`src/lib/pricing.ts`](src/lib/pricing.ts#L88-L100) tiene precios fallback hardcoded (`4` Bs para almendra/avena/esencias, `3` Bs para shot de espresso). Vincularlos directamente a los documentos de `products` (categoría `EXTRAS`) o a `settings/menuOptions` para que el admin pueda cambiar precios sin tocar código.
- **Validación de disponibilidad en reservas:** Evitar reservas duplicadas en el mismo `spotId` + `date` + `time` (actualmente no hay verificación transaccional ni restricción de colisión).
- **Idioma por defecto (`i18n`):** En [`src/i18n.ts`](src/i18n.ts#L16), `fallbackLng` es `'en'` aunque el contenido base en Firestore y los textos del negocio están en español. Revisar la estrategia de detección para que el idioma por defecto de la marca sea `'es'` y no dispare traducciones innecesarias.
- **Gestión de imágenes:** Actualmente el admin usa URLs externas o assets estáticos en `public/` (`indigo-qr-yape.png`, `logo.png`, `logo-H.png`, `menuanv.png`, etc.). Evaluar integrar Firebase Storage o Cloudflare R2 si los socios necesitan subir fotos desde el panel.
- **Pruebas automatizadas:** No hay suite de tests actualmente; añadir al menos tests unitarios para [`src/lib/pricing.ts`](src/lib/pricing.ts) y pruebas para las reglas de Firestore.
