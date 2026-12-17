# Racha de Piano

App web (PWA) para registrar la práctica de piano y mantener una racha diaria.

- Frontend: un solo `index.html`, sin build.
- Backend: Supabase (Auth + Postgres con RLS por usuario).
- Hosting: Netlify, publicando la raíz del repositorio (sin comando de build).

El registro de cuentas está restringido por una lista de emails autorizados (`public.allowed_emails`) en la base.

## Partituras

Cada pieza puede tener una partitura, guardada en el bucket privado `scores` de Supabase Storage (cada usuario solo accede a su carpeta `<user_id>/`).

- **MusicXML** (`.musicxml`, `.xml` o `.mxl` comprimido): se dibuja con [OpenSheetMusicDisplay](https://opensheetmusicdisplay.org/) y un cursor avanza al tempo y compás del metrónomo, con un compás de entrada y la opción de empezar desde cualquier compás (escribiendo el número o tocando el compás en la partitura; si está sonando, vuelve a entrar desde ahí). Los archivos de MuseScore (`.mscz`) hay que exportarlos antes: Archivo → Exportar → MusicXML.
- **Modo piano** (solo MusicXML): el botón 🎹 de arriba alterna entre la partitura y un teclado con las notas cayendo, que iluminan cada tecla cuando hay que tocarla, al mismo reloj del metrónomo. Mano derecha en violeta y mano izquierda en verde agua; A−/A+ cambian la velocidad de caída. La app recuerda el último modo.
- **PDF**: se muestra con [PDF.js](https://mozilla.github.io/pdf.js/) para leer, con el metrónomo a mano (un PDF no tiene notas que seguir).

Las librerías están copiadas en `vendor/` (sin CDN) y se cargan solo al abrir una partitura.
