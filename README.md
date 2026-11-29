# Hablemos de Artrópodos — Inscripción

Versión mínima funcional: **un solo `index.html`** (frontend) + **3 archivos `.gs`** (backend en Google Apps Script).

## Archivos

```
09_Hablemos_de_Artropodos/
├── index.html                  # Formulario completo (HTML + CSS + JS)
├── .gitignore                  # Ignora backend_appscript/
└── backend_appscript/          # Copiar a Apps Script (no subir a git público)
    ├── Code.gs                 # doPost, config, despacho
    ├── Registro.gs             # Validación y registro
    └── Utilidades.gs           # Hoja, encabezados, voucher en Drive
```

## Campos del formulario

- Apellidos y nombres (guía de mayúsculas/minúsculas intercaladas)
- Documento de identificación
- Correo electrónico
- Afiliación (institución)
- Procedencia (país)
- Rol / ocupación (Docente, Estudiante, Investigador, Profesional, Otro)

## Configuración

### Frontend (`index.html`)

En el `<script>`, cambia:

```js
const API_URL = 'REEMPLAZAR_CON_URL_WEB_APP_APPS_SCRIPT';
```

por la URL `/exec` de tu Web App de Apps Script.

### Backend (`backend_appscript/Code.gs`)

Configura:

```js
const CONFIG = {
  NOMBRE_EVENTO: 'Hablemos de Artrópodos',
  SPREADSHEET_ID: 'REEMPLAZAR_CON_SPREADSHEET_ID',
  CARPETA_VOUCHERS_ID: '', // Opcional, solo si en el futuro se adjuntan comprobantes
  NOMBRE_HOJA: 'Inscripciones'
};
```

## Despliegue del backend

1. Crea un proyecto en [script.google.com](https://script.google.com).
2. Crea/pega los archivos `Code.gs`, `Registro.gs`, `Utilidades.gs`.
3. Rellena `CONFIG` en `Code.gs`.
4. Despliega como **Web App**.
   - Ejecutar como: tu cuenta.
   - Acceso: según tu caso (para formulario público estático, normalmente “Cualquier persona” o la opción que permita al frontend llamar).
5. Copia la URL terminada en `/exec` y ponla en `index.html`.
6. Si cambias el código, crea una nueva implementación/version según el flujo de Apps Script para que `/exec` use el código nuevo.

## Hoja de cálculo

El backend crea/valida la hoja `Inscripciones` con estos encabezados:

`ID, Fecha, Apellidos y nombres, Documento de identificación, Correo electrónico, Afiliación, Procedencia, Rol, Voucher, Estado`  

`Voucher` queda vacío en esta versión (no se solicita pago/comprobante).

## Prueba local del frontend

```bash
python -m http.server 8000
```

Abre `http://localhost:8000`. El envío real requiere el backend desplegado y `API_URL` configurada.

## Certificado

En el formulario se muestra la nota: **se requiere un mínimo de 80% de asistencia para recibir el certificado**.

## Nota de diseño

El CSS es simple y genérico (azul) a propósito, para que después puedas reemplazarlo por un diseño más trabajado con imágenes y estilos propios. La lógica funcional ya está contenida en `index.html` y los `.gs`.
