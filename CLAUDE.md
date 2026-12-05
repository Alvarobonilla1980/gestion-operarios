# Control de operarios — guía para Claude

## Quién lo usa
Álvaro, jefe de equipo en Ilunion (línea con 12 puestos y unas 16 personas). **No es programador**: usa la app en un iPhone y prueba los cambios en el móvil.
- Háblale en **español sencillo**, sin jerga técnica, y con pasos numerados cuando tenga que hacer algo.
- Cada cambio va en una **rama `claude/...` con su pull request**. Él hace el merge desde el móvil. Recuérdale siempre el enlace y que pulse «Merge pull request» y luego «Confirm merge».
- Tras publicar: esperar 2-3 minutos y **cerrar la app del todo y abrirla dos veces** para que coja la versión nueva.

## Qué es
App web instalable (PWA) para repartir a los operarios en los puestos cada día. Se publica con **GitHub Pages** desde `main`: https://alvarobonilla1980.github.io/gestion-operarios/

| Archivo | Qué es |
|---|---|
| `index.html` | **Toda la app** (HTML + CSS + JS en un solo archivo, sin dependencias ni build) |
| `sw.js` | Service worker (funciona sin conexión). **Sube `VERSION` en cada cambio de `index.html`** (`operarios-vN`) |
| `manifest.webmanifest`, `icons/` | Nombre e icono al instalarla |

Origen: era un artifact de Claude («Ilunion · Control de operarios») con el equipo de Ilunion escrito en el código. Se convirtió en app genérica: empieza vacía con un asistente; la copia de seguridad de Ilunion se reconoce al restaurarla.

**Lee `HISTORIAL.md`**: resume todo lo que ha pedido, lo que eligió (y lo que descartó) y lo pendiente.

## Cómo está hecho `index.html`
- **Estado**: un objeto global `S` guardado en `localStorage["ctrlop"]` (`save()`). `normState()` normaliza y migra. Los datos solo viven en el móvil; la copia de seguridad es `JSON.stringify(S)`.
- **Pintado**: `render()` repinta todo (`#hd`, `#main`, `#tabs`, `#shr`). Pestañas `TAB`: `v1` Hoy, `v2` Equipo, `v3` ERTE, `v5` Más. Subpantallas de Más en `MORE` (`bk`, `pu`, `cuad`…). Hojas inferiores en `SHEET={t:...}` → `sheetHTML()`.
- **Acciones**: objeto `A`. Los botones llevan `data-a="accion" data-v="valor"`; el clic llama a `A[accion](valor)` y después `save(); render()` salvo que la acción devuelva `1`.
- **Listas dinámicas**: `POSTS = S.posts`, `SHORT = S.short`, `BASE = S.team` (+ `S.extra`). `OPS` = personas del día.
- **Modo Ilunion** (`S.ilu`): se activa al restaurar una copia antigua sin `S.team`. Usa las constantes `ILU_*` (equipo, puestos, reglas especiales, calendario `ILU_CAL`). `trP()` sigue a un puesto aunque se renombre (`S.pren`).
- **Funciones clave**: `generate()` (reparto; usa cachés por rendimiento), `planData()`/`msg()`/`planCanvas()` (mensaje e imagen de WhatsApp del planning), `vAbs()`/`absMsg()`/`absCanvas()` (cuadrante semanal de ausencias), `weekShift()` (turno por semana, `S.wsh`, cada `S.shcad` semanas), `setAbs()`/`setBajaDay()` (corregir ausencias), `tasksOf()` (tareas manuales `S.tasks`), `postRename()`/`postDel()` (puestos), `S.lider`/`S.zona` y `eqLine()`/`teamName()` (jefe de equipo y zona), `S.ops[nombre].foto` + `fotoSet()`/`av()` (fotos del equipo, 192 px JPG).
- **Imágenes**: se generan en canvas como **JPG** y se comparten con `navigator.share({files})` **sin título** (si no, WhatsApp en iPhone manda solo texto). Se preparan antes (`prepImg`, `prepAbsImg`) porque el iPhone exige compartir justo al tocar. Si falla, `openPV()` muestra una vista previa con «Compartir» y «mantén el dedo sobre la imagen».

## Reglas al cambiar código
- **Antes de añadir una función, acción o variable global, comprueba que el nombre no exista** (ya pasó con `shPost`, que pisó la hoja de Hoy). Las declaraciones `function` repetidas se sustituyen sin avisar, igual que las claves repetidas en `A`.
- Comprueba la sintaxis: extrae el `<script>` y pasa `node --check`.
- Prueba en Chrome sin interfaz (Playwright) a 390×844, en claro y oscuro: recorrer pestañas y hojas pulsando todos los `data-a`, sin errores de JavaScript ni nada que se salga de la pantalla. Para datos reales, restaura una copia de seguridad en el primer paso del asistente.
- No metas datos personales nuevos en el repositorio (es público).
- Textos de la interfaz en español; mantener estilo, colores y variables CSS existentes.

## Colores del cuadrante (los eligió él)
Baja rojo `#d92d20` · ERTE azul `#1570ef` (voluntario `#84caff`) · Asuntos propios verde `#12b76a` · Turno B gris `#475467` · Festivo amarillo `#fdb022` · «Trabaja» en gris suave.
