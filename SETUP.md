# Configuración — App Mata de Uchuvo

Sigue estos pasos **una sola vez** y la app quedará funcionando para siempre.

---

## PASO 1 — Crear proyecto Firebase (5 min)

1. Ve a **console.firebase.google.com** con tu cuenta de Google
2. Click **"Agregar proyecto"** → nombre: `mata-de-uchuvo`
3. Desactiva Google Analytics (no lo necesitas) → **Crear proyecto**

---

## PASO 2 — Activar servicios (5 min)

En el menú lateral de Firebase:

### Autenticación
1. **Authentication** → **Comenzar**
2. Pestaña **Método de acceso** → habilita **Correo electrónico/contraseña** → Guardar
3. Pestaña **Usuarios** → **Agregar usuario**:
   - Agrega tu correo + contraseña
   - Agrega el correo + contraseña de tu esposo

### Base de datos
1. **Firestore Database** → **Crear base de datos**
2. Elige **Modo de producción** → siguiente
3. Región: `us-east1` (o la más cercana) → **Listo**
4. Ve a la pestaña **Reglas** y reemplaza el contenido con:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
5. Click **Publicar**

### Almacenamiento de fotos
1. **Storage** → **Comenzar** → **Siguiente** → **Listo**
2. Ve a la pestaña **Reglas** y reemplaza con:
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read, write: if request.auth != null;
    }
  }
}
```
3. Click **Publicar**

---

## PASO 3 — Obtener las claves de configuración (2 min)

1. En Firebase, click en el ícono de engranaje ⚙️ → **Configuración del proyecto**
2. Baja hasta **Tus aplicaciones** → click en `</>` (Web)
3. Nombre de la app: `mata-de-uchuvo-web` → **Registrar app**
4. Copia el bloque `firebaseConfig` que aparece. Luce así:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "mata-de-uchuvo.firebaseapp.com",
  projectId: "mata-de-uchuvo",
  storageBucket: "mata-de-uchuvo.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

---

## PASO 4 — Pegar las claves en la app (2 min)

Abre el archivo `index.html` y busca esta sección cerca del final:

```javascript
const firebaseConfig = {
  apiKey:            "PEGAR-API-KEY",
  authDomain:        "PEGAR-AUTH-DOMAIN",
  ...
};
```

Reemplaza los valores `"PEGAR-..."` con tus valores reales.

---

## PASO 5 — Publicar en GitHub Pages (5 min)

1. Ve a **github.com** → **New repository**
2. Nombre: `mata-de-uchuvo`
3. Público ✅ → **Create repository**
4. En la terminal de tu Mac:

```bash
cd /Users/adiazescobar/mata-de-uchuvo
git init
git add index.html
git commit -m "App censo arboreo v1"
git branch -M main
git remote add origin https://github.com/adiazescobar/mata-de-uchuvo.git
git push -u origin main
```

5. En GitHub: Settings → Pages → Source: **Deploy from branch** → Branch: `main` → Save
6. En 1-2 minutos tu app estará en: **https://adiazescobar.github.io/mata-de-uchuvo**

---

## PASO 6 — Instalar en el celular (opcional pero recomendado)

**En iPhone (Safari):**
1. Abre la URL en Safari
2. Toca el botón compartir (cuadrado con flecha)
3. **"Agregar a pantalla de inicio"**
4. La app aparece como ícono en tu pantalla — funciona como app nativa

**En Android (Chrome):**
1. Abre la URL en Chrome
2. Menú (3 puntos) → **"Agregar a pantalla de inicio"**

---

## PASO 7 — Primera vez que abres la app

1. Inicia sesión con tu correo y contraseña
2. La app te preguntará si quieres importar los **14 árboles del inventario inicial** → toca **Aceptar**
3. Los árboles aparecen en el mapa y en la lista

---

## Uso diario

| Qué quieres hacer | Cómo |
|---|---|
| Ver todos los árboles en el mapa | Tab 🗺️ Mapa |
| Buscar un árbol específico | Tab 🌳 Árboles → buscar |
| Ver tareas pendientes | Tab ✅ Tareas |
| Agregar un árbol nuevo en la finca | Tab ➕ Agregar → GPS → fotos |
| Agregar tarea a un árbol | Abrir el árbol → "+ Tarea" |
| Marcar tarea como hecha | Tocar el círculo de la tarea |
| Agregar fotos a un árbol existente | Abrir el árbol → "Agregar fotos" |
| Editar información | Abrir el árbol → ✏️ Editar |

---

## Notas técnicas

- **Sincronización:** Los cambios que hace tu esposo en su celular aparecen automáticamente en el tuyo (tiempo real via Firestore).
- **Sin señal:** La app guarda todo localmente y sincroniza cuando hay conexión (offline persistence).
- **Fotos:** Se guardan en Firebase Storage. El nivel gratuito incluye 5 GB — suficiente para miles de fotos.
- **Costo:** Firebase Spark (gratuito) soporta hasta 50.000 lecturas/día y 20.000 escrituras/día — más que suficiente para este uso.
