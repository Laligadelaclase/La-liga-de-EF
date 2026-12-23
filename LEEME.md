# Liga de Educación Física · Publicar en la-liga-de-ef.web.app

Igual que hiciste con la Liga PAE. Necesitas el Mac. Unos 15 minutos.

## Paso 1 · Crear el proyecto de Firebase
1. Entra en https://console.firebase.google.com con tu cuenta @pm.csfa.es.
2. **Crear un proyecto** → nombre `la-liga-de-ef` → desactiva Google Analytics → **Crear**.
3. Debajo del nombre aparece el **ID del proyecto**. Si no es exactamente `la-liga-de-ef`, apúntalo: lo usarás en el paso 6.

## Paso 2 · Activar el acceso con Google
1. Menú de la izquierda: **Authentication → Comenzar**.
2. **Google → Habilitar** → elige tu correo → **Guardar**.

## Paso 3 · Crear la base de datos
1. Menú de la izquierda: **Firestore Database → Crear base de datos**.
2. Ubicación: **europe-southwest1 (Madrid)** → **Modo de producción** → **Crear**.

## Paso 4 · Registrar la app web
1. Rueda dentada (arriba a la izquierda) → **Configuración del proyecto**.
2. Abajo, en **Tus apps**, pulsa el icono **`</>`** (Web).
3. Apodo `Liga EF` y **marca también «Configurar Firebase Hosting»** → **Registrar app**.
4. No hace falta copiar nada: pulsa **Siguiente** hasta el final. La app lee sola esos datos.

## Paso 5 · Subir los archivos a GitHub
1. En GitHub, con la cuenta **Laligadelaclase**: **New repository** → nombre `La-liga-de-EF` → **Public** → **Create repository**.
2. Pulsa **uploading an existing file**.
3. Abre la carpeta `Liga-EF` del zip, selecciona **todo lo que hay dentro** (también la carpeta `icons`) y arrástralo.
4. **Commit changes**.

El repositorio es público, pero no lleva ningún nombre de alumno: los alumnos se guardan en Firebase, y solo los ve quien entra con permiso.

## Paso 6 · Publicar (Terminal del Mac)
Copia y pega esta línea entera en el Terminal y pulsa Intro:

```
mkdir -p ~/liga-ef-web && cd ~/liga-ef-web && curl -fsSL https://github.com/Laligadelaclase/La-liga-de-EF/archive/refs/heads/main.tar.gz | tar xz --strip-components=1 && npx firebase-tools deploy --only hosting,firestore:rules --project la-liga-de-ef
```

Si en el paso 1 el ID salió distinto, cambia el `la-liga-de-ef` del final por ese ID.
Cuando acabe pone **Deploy complete!** y la dirección.

## Paso 7 · Entrar
1. Abre **https://la-liga-de-ef.web.app** → **Entrar con Google**.
2. Para dar acceso a otro profe: **Ajustes → Cuenta y acceso de profesores** → su correo → **Dar acceso**.

## Paso 8 · Pasar los alumnos y los puntos
1. En la Liga EF de Claude: **Ajustes → Copia de seguridad → Preparar copia → Copiar**.
2. En la nueva: **Ajustes → Copia de seguridad → Restaurar una copia** → pega → **Restaurar**.

## Paso 9 · Comprobar que nadie más la ve
1. Abre una **ventana de incógnito** (Cmd + Mayús + N en Chrome).
2. Entra en https://la-liga-de-ef.web.app.
3. Tiene que salir **solo la pantalla de Entrar con Google**, sin ningún alumno. Si ves alumnos, para y avísame.

## Si algo falla
- **auth/configuration-not-found**: falta el paso 2.
- **«La cuenta no tiene acceso»**: esa persona no está en la lista del paso 7.
- **La página se queda en blanco o da error de apiKey**: falta el paso 4 (registrar la app web marcando Hosting). Hazlo y vuelve a pegar la línea del Terminal.
- **No ves un cambio**: recarga la página con Cmd + Mayús + R.
