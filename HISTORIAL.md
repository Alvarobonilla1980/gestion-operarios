# Historial de la conversación con Claude (27 nov – 5 dic 2026)

Resumen de lo que Álvaro ha pedido y de lo que se ha decidido, para seguir trabajando desde Claude Code sin perder el hilo. Las reglas para trabajar están en `CLAUDE.md`.

## Cómo empezó
- La app nació como un artifact de Claude: **«Ilunion · Control de operarios»**. Llevaba el equipo, los puestos, el calendario y las reglas de Ilunion escritos en el código, y guardaba los datos en el navegador.
- En GitHub había dos repos con una versión antigua y rota de una app parecida («Planning de Equipo»): `gestion-operarios` (archivo `ga`) y `control-operarios` (código dentro de `README.md`). Tenían código cortado y no arrancaban. Se arreglaron (PR #1-#3 aquí y PR #1 en `control-operarios`).
- Se hizo público `gestion-operarios`, se activó GitHub Pages y se sustituyó la app genérica por la de Ilunion (PR #4).

## Lo que pidió y cómo quedó (por orden)
1. **App instalable en el móvil** (PWA): icono, pantalla completa, funciona sin conexión.
2. **Asistente de inicio completo** y **pegar la copia de seguridad en el primer paso**.
3. **App vacía para cualquier jefe de equipo**: crear desde cero área, puestos y equipo. Su copia de Ilunion se reconoce al restaurarla (`S.ilu`).
4. **Asistente para añadir sin empezar de cero** (Más → Asistente de inicio abre en Puestos, con botón Guardar) y **Empezar de cero** con doble confirmación.
5. **Tarjetas de puestos descentradas** por avisos largos: arreglado.
6. **Mejoras generales**: el planning es 15 veces más rápido, recordatorio de copia de seguridad, botón Compartir copia, accesibilidad.
7. **WhatsApp más vistoso**: nombre primero y luego el puesto; envío **como imagen**.
8. **Tareas manuales** para la gente de Apoyo (barrer, Trim 3, motores…), que salen en el WhatsApp. Luego, botón **Asignar tarea** arriba, para un día o toda la semana; quien tiene tarea queda reservado al generar.
9. En la foto, **cada persona una sola vez** aunque esté en dos puestos (puestos y horas en la misma fila).
10. **Volver a Hoy tras enviar** por WhatsApp, más el aviso «enviado a las…» y «cambiado después de enviarlo».
11. **Puestos**: añadir, renombrar, ordenar y eliminar (Más → Puestos).
12. **Cuadrante semanal de ausencias** como su hoja de Excel, pero sin números. Una fila por persona y una columna por día, con Baja, ERTE, ERTE voluntario, Asuntos propios y Turno B. Lleva semana del año y turno de la semana (mañana o tarde, 1.ª o 2.ª semana, cambio cada 2 semanas). Cada casilla se corrige a mano, y tocando el día se marca **laborable, festivo o ERTE de todo el equipo**. Se envía por WhatsApp como imagen o texto.
13. Ajustes del cuadrante que eligió él: «**Turno B**» en vez de «Otro turno»; la **baja manda** sobre el festivo y el ERTE; «**Trabaja**» en los huecos; colores fuertes (Baja rojo, ERTE azul, AP verde, Turno B gris oscuro, **Festivo amarillo**). Probó un diseño «más sencillo» y **prefirió el anterior**, que es el que está.
14. **La foto no se enviaba** desde el iPhone: ahora es JPG, se comparte sin título y, si el iPhone no abre el menú de compartir, sale una vista previa con «Compartir por WhatsApp» y la opción de mantener el dedo sobre la imagen.
15. **Jefe de equipo y zona** en el asistente y en Más (él: *Alvaro Bonilla*, zona *Chasis*). Salen en el WhatsApp. **Fotos de cada persona** en su ficha, también en la imagen del planning.
16. **Revisión completa de la app** (5 dic): un robot pulsó todos los botones en claro, oscuro, modo Ilunion y asistente, sin errores. Se arreglaron:
    - **Pantalla en blanco para siempre** al eliminar a una persona (o «Olvidar» a un refuerzo) que hacía 4 h + 4 h en algún planning. Ahora se quita también de esa pareja, y los móviles que ya estuvieran así se arreglan solos al abrir.
    - Al **cambiar el nombre** de una persona se perdían sus **tareas manuales**.
    - Al renombrar o quitar un puesto no se actualizaba quién lo hace «solo 4 h».
    - Textos: «Falta 1 persona», «hay 1 disponible», «Diciembre de 2026».
17. **Al eliminar a una persona, los días pasados se quedan como estaban** (lo eligió él). Solo se quita de hoy en adelante. Su nombre queda guardado aparte (`S.ops[nombre].gone`) para que los plannings antiguos lo sigan mostrando; no sale en el equipo ni en los refuerzos y se puede volver a añadir a alguien con ese nombre. Igual con «Olvidar» un refuerzo.
18. **Ideas nuevas** (5 dic). Lo que más le cuesta: los cambios de última hora y hacer el planning (tener que retocar mucho). Eligió: estadísticas de reparto, matriz de polivalencia y copia de seguridad como archivo. Aspecto: no contestó, así que se deja como está. «Falta alguien» (cubrir solo un puesto) no le supone mucho problema.
19. **Matriz de polivalencia** (Más → Polivalencia): tabla de personas por puestos con ✔ sabe, 4 h y **restringido** (lo pidió él: sabe hacerlo, pero la app no lo pone sola, solo él a mano; `S.ops[nombre].rx`). Fila «Saben» en rojo si lo sabe hacer menos de 2 personas (sin contar restringidos). Se envía como imagen. Tocar una casilla abre las opciones de ese puesto.
20. **Copia de seguridad como archivo** (Más → Copia de seguridad → «Guardar copia en un archivo»): abre el menú de compartir para guardarla en Archivos/iCloud o mandarla por WhatsApp (`copia-operarios-AAAA-MM-DD.json`). Para restaurar, «Elegir archivo de copia», también en el primer paso del asistente; pegar el texto sigue funcionando. El aviso en Hoy sale si pasa más de una semana. Arreglado de paso: al restaurar desde el asistente se borraban jefe de equipo, zona y área.
21. **Estadísticas de reparto** (Más → Estadísticas de reparto): tabla de personas por puestos con cuántas veces ha hecho cada uno cada puesto (este mes, mes pasado o 3 meses; 4 h + 4 h cuenta 1 vez para cada uno). Avisos arriba: quién **repite mucho** un puesto (≥ 3 veces y ≥ 1,8 veces lo normal) y quién **sabe hacer un puesto y no lo ha hecho nunca** (con 10 días de planning o más). Los restringidos no cuentan como «sabe».
22. **El botón «Enviar» dentro del Cuadrante enviaba el planning del día** (11 dic). Ahora, en Más → Cuadrante, abre «Enviar cuadrante» con el de la pestaña que esté abierta: Ausencias (imagen, texto o copiar) o Puestos (WhatsApp o copiar). En el resto de pantallas sigue abriendo el planning del día.
23. **Volver atrás después de enviar el cuadrante** (11 dic), como ya hacía el planning. Al enviarlo como imagen o texto, se cierra y vuelve a donde estaba antes de abrir el cuadrante: a Hoy si entró desde «Ver cuadrante de la semana», o al menú Más si entró desde ahí. «Copiar mensaje» no se va, porque luego hay que pegarlo.

## Pendiente o a vigilar
- La foto del planning **ya llega bien por WhatsApp** (confirmado el 5 dic).
- Los datos viven solo en el móvil: recordarle de vez en cuando que haga **copia de seguridad**.
- Preguntarle qué retoca más al generar el planning, con ejemplos reales, para que salga bien a la primera.
- El repo `control-operarios` tiene una copia antigua de la app genérica; no se usa.
