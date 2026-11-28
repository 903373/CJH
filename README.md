# Control de Ensayos · Sección de Instrumentos CJH 2027

App web para pasar lista escaneando QR con el móvil. Datos en Google Sheets. Funciona sin cobertura (guarda en el móvil y sube al volver la red).

## Montaje (15 min, una sola vez)

**1. Hoja de cálculo**
1. Crea un Google Sheets nuevo → *Extensiones › Apps Script*.
2. Borra lo que haya, pega `apps-script/Code.gs` y **cambia el `PIN`** de la línea 6. Guarda.
3. Vuelve a la hoja y recarga: aparece el menú **Cofradía** → *Preparar hojas* (acepta los permisos).
4. En la pestaña **Miembros** pon a la gente (borra los ejemplos). Deja el ID vacío y usa *Cofradía › Generar IDs*.

**2. Publicar el script**
Apps Script → *Implementar › Nueva implementación › Aplicación web*
- Ejecutar como: **Yo** · Quién tiene acceso: **Cualquier usuario**
- Copia la URL que acaba en `/exec`.

> Si cambias el código después: *Implementar › Gestionar implementaciones › ✏️ › Nueva versión* (así la URL no cambia).

**3. Publicar la app (GitHub Pages)**
Sube todo menos `apps-script/` al repo → *Settings › Pages › Branch: main / root*. Tendrás `https://TU-USUARIO.github.io/ENSAYOS-CJH-2027/`.

**4. En cada móvil**
Abre la URL **desde Chrome o Safari, en su dirección https** (no como archivo descargado: ahí el navegador bloquea la cámara) → pega la URL `/exec`, el PIN y tu nombre → *Añadir a pantalla de inicio*.

**5. QR**
Abre `…/qr.html` en el ordenador → *Cargar desde la hoja* → Imprimir (9 tarjetas por A4, tamaño carta). Plastifica.

## Uso en el ensayo
- El nombre del ensayo se pone solo (`Ensayo dd/mm/aaaa`). Si hay dos móviles validando, que usen **el mismo nombre**.
- **Para quitar** a alguien marcado por error: tócalo en la lista de Presentes (o «✓ Quitar» en «A mano»).
- Si la cámara falla, **📸 Foto** abre la cámara del móvil y lee el QR de la foto.
- Verde = registrado · Naranja = ya estaba · Rojo = QR desconocido.
- Pestaña **Faltan** para ver quién no ha venido. *Marcar a mano* si alguien olvida el QR.

## Qué verás en la hoja
- **Resumen**: asistencias y % de cada uno con colores (se actualiza solo).
- **Asistencia**: registro con fecha, hora y quién validó.
- **Matriz**: tabla persona × ensayo con ✓ (se actualiza sola).

Si algo sale raro en Resumen o Matriz: *Cofradía › Reparar Resumen y Matriz*.
Para borrar un ensayo entero: borra sus filas en **Asistencia**; desaparece de los móviles al sincronizar.

Dar de baja a alguien: marca la casilla *Baja* en Miembros (su historial se conserva). Casilla vacía = activo.
Borrar a alguien del todo: elimina su fila en Miembros; en un minuto desaparecen también sus filas de Asistencia, Resumen y Matriz (no se puede deshacer, salvo con *Archivo › Historial de versiones*).


## App de miembros (consultar ensayos, calendario y avisos)

Está en la carpeta `miembros/` del mismo repositorio → `https://TU-USUARIO.github.io/ENSAYOS-CJH-2027/miembros/`

**Montaje (una vez):**
1. Pega el `Code.gs` nuevo en Apps Script. Arriba, en `APP_MIEMBROS_URL`, pon la dirección de la app de miembros. Guarda.
2. En la hoja: *Cofradía › Preparar hojas*. Aparecen las pestañas **Calendario** y **Avisos**, y en **Miembros** las columnas **Código personal** y **Enlace personal** (se rellenan solas).
3. *Implementar › Gestionar implementaciones › ✏️ › Nueva versión* (la URL /exec no cambia).
4. En `miembros/index.html`, línea `const API = '…'`, pega la URL /exec (la misma de la app de validar). Sube la carpeta `miembros/` a GitHub.
5. Manda a cada miembro su **enlace personal** por WhatsApp: al abrirlo entra directamente. Que lo añada a la pantalla de inicio.

**Día a día:**
- **Calendario:** una fila por ensayo o acto. En *Tipo* elige «Ensayo ordinario», «Ensayo general» o «Acto». Los ensayos generales cuentan como generales según la fecha del calendario.
- **Avisos:** una fila por aviso (fecha, título, texto y, si quieres, un enlace a un PDF de Drive o una web). Desmarca *Visible* para ocultarlo.
- **Miembro nuevo:** añádelo en Miembros y usa *Cofradía › Generar IDs y códigos*.
- Si un código se filtra, bórralo de la celda y vuelve a generar: el viejo deja de funcionar.
- Los mínimos (8 ordinarios + 2 generales) se cambian arriba en `Code.gs`.
