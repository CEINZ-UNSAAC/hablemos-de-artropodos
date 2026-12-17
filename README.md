# Hablemos de Artrópodos — Inscripción

Versión mínima funcional: **un solo `index.html`** (frontend) + **4 archivos `.gs`** (backend en Google Apps Script).

## Archivos

```
09_Hablemos_de_Artropodos/
├── index.html                  # Formulario + consulta de inscripción (HTML + CSS + JS)
├── fondo.jpg                   # Fondo vertical (imagen del evento)
├── logo.png                    # Logo horizontal
├── favicon.png                 # Favicon con el logo negro de CEINZ
├── CEINZ_blanco.png            # Logo de CEINZ (organiza) para fondos oscuros
├── colaboradores_pie/
│   ├── acib.png                # Logo ACIB (versión optimizada para web)
│   ├── ebk.png                 # Logo EBK (versión optimizada para web)
│   └── logo_inia.png           # Logo INIA (versión optimizada para web)
├── .gitignore                  # Ignora backend_appscript/
└── backend_appscript/          # Copiar a Apps Script (no subir a git público)
    ├── Code.gs                 # doPost/doGet, config, despacho
    ├── Registro.gs             # Validación y registro
    ├── Consulta.gs             # Consulta por documento de identificación
    └── Utilidades.gs           # Hoja, encabezados, guardado en Sheets
```

## Campos del formulario

- Apellidos y nombres (guía de mayúsculas/minúsculas intercaladas)
- Tipo de documento + número (DNI: 8 dígitos; otro documento: especificar tipo)
- Correo electrónico
- Afiliación (lista desplegable con universidades de Cusco; UNSAAC por defecto; Otro permite escribir)
- Procedencia (país)
- Rol / ocupación (Docente, Estudiante, Investigador, Profesional, Otro)

## Evento

El evento es **gratuito**. La asistencia se registrará por este medio.

## Asistencia (plan)

- Se registrará asistencia por documento de identificación, validando contra la hoja `Inscripciones`.
- Se prevén **3 sesiones**, con registro de **inicio** y **final** (hora registrada por el servidor).
- Propuesta de implementación: una página `asistencia.html` + acción `Asistencia` en Apps Script que guarde filas en una hoja `Asistencias` con: `Fecha/Hora, Sesión, Momento (Inicio/Final), Documento, Nombres`.
- Proyecto Apps Script: `1LAB6vEgFxLsY6HHltrrPqrPc6aBslJFDT8GzFTIfnfCJaQKM4LMv_PCG`.

## Colaboradores

El pie de página muestra los logos de las instituciones:

- **Organiza:** CEINZ — Centro de Investigación Zoológica (`CEINZ_blanco.png`).
- **Colaboradores:** ACIB, EBK Kosñipata e INIA (versiones optimizadas en `colaboradores_pie/`).

Si agregas o cambias logos, colócalos en `colaboradores_pie/` y actualiza las rutas dentro de `<footer class="pie">` en `index.html`. Las versiones `acib.png` y `ebk.png` se generaron a partir de los archivos originales para reducir el peso de la página.

## Configuración

### Frontend (`index.html`)

En el `<script>`, configura la URL `/exec` de tu Web App de Apps Script:

```js
const API_URL = 'https://script.google.com/macros/s/.../exec';
```

### Backend (`backend_appscript/Code.gs`)

Configura:

```js
const CONFIG = {
  NOMBRE_EVENTO: 'Hablemos de Artrópodos',
  SPREADSHEET_ID: 'REEMPLAZAR_CON_ID_DE_GOOGLE_SHEET',
  NOMBRE_HOJA: 'Inscripciones'
};
```

> El enlace que compartiste corresponde al **proyecto de Apps Script**:  
> `https://script.google.com/u/2/home/projects/1LAB6vEgFxLsY6HHltrrPqrPc6aBslJFDT8GzFTIfnfCJaQKM4LMv_PCG/edit`  
> Ahí debes pegar los `.gs`. `SPREADSHEET_ID` debe ser el ID del **Google Sheet** donde se guardarán las inscripciones (el ID va en la URL del Sheet: `docs.google.com/spreadsheets/d/<ID>/edit`).

## Despliegue del backend

1. Abre el proyecto de Apps Script.
2. Copia/pega `Code.gs`, `Registro.gs`, `Consulta.gs`, `Utilidades.gs`.
3. Rellena `SPREADSHEET_ID` en `Code.gs`.
4. Despliega como **Web App**.
   - Ejecutar como: tu cuenta.
   - Acceso: según tu caso (para formulario público estático, normalmente “Cualquier persona”).
5. Copia la URL terminada en `/exec` y ponla en `index.html`.
6. Si cambias el código, crea una nueva implementación/versión para que `/exec` use el código nuevo.

## Hoja de cálculo

El backend crea/valida la hoja `Inscripciones` con estos encabezados:

`ID, Fecha, Apellidos y nombres, Documento de identificación, Correo electrónico, Afiliación, Procedencia, Rol, Estado`

No se guardan comprobantes ni vouchers.

## Consulta

`index.html` incluye una sección "Consultar inscripción". Envía `POST` con `{ "tipo": "Consulta", "documento": "..." }` al mismo `API_URL`. El backend busca la última fila cuyo documento coincida (acepta el número o el formato guardado, ej. `DNI: 12345678`).

## Prueba local del frontend

```bash
python -m http.server 8000
```

Abre `http://localhost:8000`. El envío real requiere el backend desplegado y `API_URL` configurada.

## Diseño

El diseño usa un esquema azul oscuro con las imágenes del proyecto:

- `fondo.jpg` como fondo vertical fijo, con una capa de oscurecimiento para mantener legibilidad.
- `logo.png` en una cabecera azul marino (`#000718`) para integrarse con el fondo del propio logo.
- Tarjeta translúcida oscura para el formulario y la consulta.
- Botones principales con efecto animado tipo “voltage” (chispas y partículas al pasar el cursor).
- `favicon.png` generado a partir de `CEINZ.png` (logo negro de CEINZ) para la pestaña del navegador.

Si cambias las imágenes, mantén los nombres `fondo.jpg` y `logo.png` o actualiza las referencias en `index.html` (CSS `url("fondo.jpg")` y `<img src="logo.png">`).
