# Amigo Invisible (PWA, sin cuentas)

App web instalable (Android/iOS) para el amigo invisible. Cualquiera entra con un código o link, sin registrarse.
Los datos se guardan en Firebase Firestore (gratis).

## 1. Crear la base de datos (5 min)
1. Entrá a https://console.firebase.google.com → **Agregar proyecto** (sin Analytics).
2. **Compilación → Firestore Database → Crear base de datos** (modo producción, cualquier región).
3. Pestaña **Reglas** → pegá el contenido de `firestore.rules` → **Publicar**.

## 2. Pegar la configuración
1. Engranaje ⚙ → **Configuración del proyecto** → "Tus apps" → ícono **</>** (web) → registrá la app.
2. Copiá `apiKey`, `authDomain`, `projectId`, `appId` en `firebase-config.js`.

## 3. Publicar (necesita HTTPS para poder instalarse)
La más simple: https://app.netlify.com/drop → arrastrá esta carpeta completa. Te da un link `https://algo.netlify.app`.
(También sirve GitHub Pages o Firebase Hosting.)

## 4. Usar
Abrí el link en el celular → te ofrece agregar a inicio (iPhone: Compartir → Agregar a inicio).
Creá el grupo, compartí el código o el botón "Copiar link", y sorteá cuando estén todos.

Nota: las reglas son abiertas (quien tenga el código de 6 letras puede leer/escribir ese grupo). Es suficiente para un juego entre amigos, no para datos sensibles.
