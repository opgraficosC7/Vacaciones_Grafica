# Vacaciones del personal — versión web

Aplicación de una sola página (`index.html`) que se aloja en **GitHub Pages**. El acceso es con cuenta de **Google** y los datos se guardan en **Firebase (Firestore)**, así que todo el equipo autorizado ve y edita la misma información en tiempo real.

Archivos:

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación |
| `firebase-config.js` | Datos de TU proyecto de Firebase (lo completás vos) |
| `firestore.rules` | Reglas de seguridad que se pegan en Firebase |

> Es gratis con el plan Spark de Firebase para un uso como este (pocas personas, pocos datos).

---

## 1. Crear el proyecto en Firebase

1. Entrá a <https://console.firebase.google.com> con tu cuenta de Google y tocá **Agregar proyecto**. Poné un nombre (por ejemplo `vacaciones-personal`). Google Analytics no hace falta.
2. En la página del proyecto tocá el ícono **`</>` (Web)** para registrar una app. Ponele un nombre y **no** marques "Firebase Hosting".
3. Te muestra un bloque `firebaseConfig`. **Copiá sus valores en el archivo `firebase-config.js`**.

## 2. Activar el ingreso con Google

1. Menú **Compilación → Authentication → Comenzar**.
2. Pestaña **Sign-in method** → **Google** → Habilitar → elegí un correo de soporte → Guardar.
3. Pestaña **Settings → Dominios autorizados → Agregar dominio** y agregá el de GitHub Pages: `TU-USUARIO.github.io` (sin `https://` y sin ruta).

## 3. Crear la base de datos y las reglas de seguridad

1. Menú **Compilación → Firestore Database → Crear base de datos**. Elegí una región cercana (por ejemplo `southamerica-east1`, São Paulo) y **modo producción**.
2. Pestaña **Reglas**: borrá lo que haya, pegá el contenido de `firestore.rules` y tocá **Publicar**.

## 4. Autorizar a las personas que pueden entrar

Solo pueden usar la app las cuentas que figuren en la colección `usuarios`:

1. En **Firestore Database → Datos** tocá **Iniciar colección** y poné `usuarios` como ID de la colección.
2. **ID del documento = el correo de Google en minúsculas** (por ejemplo `ana@gmail.com`). Agregá un campo cualquiera (por ejemplo `activo` = `true`) y guardá.
3. Repetí con cada persona que deba tener acceso. Para quitar el acceso, borrá su documento.

Hacelo primero con tu propio correo.

## 5. Subir la app a GitHub Pages

1. Creá un repositorio en GitHub (puede ser público: los datos están protegidos por las reglas, no por ocultar el código).
2. Subí `index.html` y `firebase-config.js` (y si querés `README.md` y `firestore.rules`).
3. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `(root)` → Save**.
4. Al cabo de uno o dos minutos la app queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## 6. Pasar los datos que ya tenés cargados

1. Abrí la versión anterior (el archivo `.html` local) y tocá **Exportar copia (.json)**.
2. Entrá a la app web con tu cuenta y tocá **Importar**, eligiendo ese archivo. Reemplaza los datos compartidos por los del archivo.

---

## Cómo funciona

- Cualquier cuenta autorizada puede cargar, editar y borrar. Los cambios aparecen enseguida en las pantallas de las demás personas conectadas.
- Cada persona, cada período de vacaciones y cada feriado es un documento separado, así que dos personas pueden editar cosas distintas a la vez sin pisarse. Si dos editan **lo mismo** al mismo tiempo, queda lo último que se guardó.
- Si alguien que no está en `usuarios` intenta entrar, ve el mensaje "La cuenta … no está autorizada".
- Los PDF y el Excel se generan en el navegador de cada persona.
- **Borrar todo** e **Importar** afectan a todo el equipo. Conviene usar **Exportar copia (.json)** de vez en cuando como respaldo.

## Probarla en tu computadora

Los módulos de JavaScript no funcionan abriendo el archivo con doble clic. Desde la carpeta de la app:

```
python3 -m http.server 8000
```

y abrí <http://localhost:8000>. En Firebase → Authentication → Dominios autorizados ya viene `localhost` habilitado.

## Si algo falla

| Síntoma | Qué revisar |
|---|---|
| "Falta configurar Firebase" | Completar `firebase-config.js` |
| `auth/unauthorized-domain` al ingresar | Agregar `TU-USUARIO.github.io` en Authentication → Dominios autorizados |
| "La cuenta … no está autorizada" | Crear el documento en `usuarios` con el correo exacto, en minúsculas |
| Se pide ingresar pero se cierra la ventana | Permitir ventanas emergentes para el sitio |
| Error `permission-denied` | Revisar que las reglas de `firestore.rules` estén publicadas |
