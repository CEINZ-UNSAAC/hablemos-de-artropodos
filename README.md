# Hablemos de Artrópodos — Asistencia

Versión actual: **`index.html`** con el formulario de asistencia y **`formulario.html`** con el formulario de inscripción (reabierto) + **5 archivos `.gs`** (backend en Google Apps Script). `inscripcion-cerrada.html` se conserva solo como respaldo.

## Archivos

```
09_Hablemos_de_Artropodos/
├── index.html                  # Registro de asistencia (HTML + CSS + JS)
├── formulario.html             # Inscripción abierta (formulario anterior)
├── inscripcion-cerrada.html    # Respaldo del formulario de inscripción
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
    ├── Asistencia.gs           # Claves, horarios y registro de asistencia
    └── Utilidades.gs           # Hoja, encabezados, guardado en Sheets
```

## Asistencia

Las inscripciones están **reabiertas** en `formulario.html`; `index.html` mantiene el formulario de asistencia. `inscripcion-cerrada.html` queda como respaldo del formulario original.

- El evento es **gratuito**. Inscríbete en `formulario.html` y registra tu asistencia en `index.html`.
- En `index.html` hay un botón **“Ir al formulario de inscripción”** que lleva a `formulario.html`.
- Sesiones: **17 de diciembre** y **18 de diciembre** (en ese orden).
- Registros permitidos:
  - **17 de diciembre:** Inicio (14:00-15:00), Medio (16:30-17:30) y Final (19:00-20:00).
  - **18 de diciembre:** Inicio (07:30-08:30) y Final (13:00-13:30).
- Se pide **clave de asistencia**; se valida en el servidor contra la hoja `Claves` (8 claves de insectos). Solo funciona una clave exacta, activa y válida para la sesión/momento elegidos (los comodines sirven para cualquier sesión/momento).
- Claves iniciales: 3 para el 17 (`AXM71V`, `QRJ42D`, `ZPT95K`), 3 para el 18 (`TKF38B`, `JWN64M`, `VDS27R`) y 2 comodines (`CYR50L`, `MPH83N`).
- Para crear la hoja: ejecuta `configurarHojaClaves()` en Apps Script (o `clasp run configurarHojaClaves`). Devuelve la URL de la hoja para editar las claves.
- Para cambiar claves: edita la hoja `Claves` en el Google Sheet; no necesitas nueva implementación si solo cambias valores.
- La hora la registra el servidor (Apps Script, `America/Lima`), no el navegador.
- Se valida que el documento exista en la hoja `Inscripciones`; si no, muestra error.
- Se evitan duplicados: mismo documento + sesión + momento solo se guarda una vez.
- El registro se abre 10 minutos antes de cada horario. Si pasan 15 minutos desde el inicio, el registro se guarda como **tarde**; si ya pasaron 30 minutos desde el fin, el registro se cierra. Solo se acepta la fecha de la sesión elegida (17 o 18 de diciembre de 2026).
- Proyecto Apps Script: `1LAB6vEgFxLsY6HHltrrPqrPc6aBslJFDT8GzFTIfnfCJaQKM4LMv_PCG`.
- Implementación activa: `@14` (`inscripcion-abierta-asistencia-2026-12-17`). URL `/exec` ya actualizada en `index.html` y `formulario.html`.

## Evento

El evento es **gratuito**. La asistencia se registrará por este medio.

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
2. Copia/pega `Code.gs`, `Registro.gs`, `Consulta.gs`, `Asistencia.gs` y `Utilidades.gs`.
3. Rellena `SPREADSHEET_ID` en `Code.gs`.
4. Despliega como **Web App**.
   - Ejecutar como: tu cuenta.
   - Acceso: según tu caso (para formulario público estático, normalmente “Cualquier persona”).
5. Copia la URL terminada en `/exec` y ponla en `index.html`.
6. Si cambias el código, crea una nueva implementación/versión para que `/exec` use el código nuevo.
7. Para crear/ver la hoja `Claves`, abre en el navegador: `<URL>/exec?accion=configurarClaves`.

## Hoja de cálculo

El backend crea/valida la hoja `Inscripciones` con estos encabezados:

`ID, Fecha, Apellidos y nombres, Documento de identificación, Correo electrónico, Afiliación, Procedencia, Rol, Estado`

No se guardan comprobantes ni vouchers.

## Consulta

El backend acepta `{ "tipo": "Consulta", "documento": "..." }` en el mismo `API_URL` y busca la última fila cuyo documento coincida (acepta el número o el formato guardado, ej. `DNI: 12345678`). La sección visible de consulta está en `formulario.html`.

## Hoja de asistencias

El backend crea/valida la hoja `Asistencias` con estos encabezados:

`ID, FechaHoraServidor, Sesion, Momento, Documento, Nombres, Afiliacion, Estado`

`FechaHoraServidor` se guarda con la zona horaria de la sesión de Apps Script (`America/Lima`). Cada combinación documento + sesión + momento se registra una sola vez. `Estado` es `Registrado` o `Registrado (tarde)` cuando el registro se hizo fuera del horario normal.

## Hoja de claves

El backend crea/valida la hoja `Claves` con estos encabezados:

`Clave, Sesion, Momento, Estado`

Si `Sesion` o `Momento` están vacíos, la clave sirve para cualquier sesión/momento. `Estado` en `Inactiva` la deshabilita. El código la llena la primera vez con las 8 claves de insectos. Si no aparece la hoja, ejecuta `configurarHojaClaves()` desde Apps Script o con `clasp run configurarHojaClaves`; la función crea la hoja y devuelve su URL.

## Envío de inscripción

`formulario.html` envía `POST` con:

```json
{ "tipo": "Participante", "apellidosNombres": "García López, Juan Carlos", "dni": "DNI: 12345678", "correo": "correo@ejemplo.com", "afiliacion": "UNSAAC", "procedencia": "Perú", "rol": "Estudiante" }
```

## Envío de asistencia

`index.html` envía `POST` con:

```json
{ "tipo": "Asistencia", "documento": "DNI: 12345678", "sesion": "17", "momento": "Inicio", "clave": "AXM71V" }
```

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
