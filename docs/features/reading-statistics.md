# Estadísticas e historial de lectura

## 1. Objetivo

Este módulo registra la relación de la persona con los libros, el progreso y las experiencias de lectura. Debe representar tanto libros gestionados desde la aplicación como lecturas anteriores o realizadas en otros soportes.

**Estadísticas e historial son secciones independientes y relacionadas.** Las estadísticas resumen y analizan la actividad; el historial presenta cronológicamente los acontecimientos y experiencias de lectura.

## 2. Libro, ficha y archivo

El libro representa la obra y conserva la información asociada. La ficha de recopilación es un documento persistente que presenta y organiza información del libro, pero no es su propietaria exclusiva. El archivo digital es cada documento concreto importado, inicialmente PDF o EPUB.

Un libro puede tener varios archivos. La persona decide si distintas ediciones se agrupan bajo un mismo libro o se registran como libros independientes. Cuando se registran por separado, sus experiencias de lectura, frases, resaltados, marcadores y valoraciones no se comparten automáticamente.

La información del libro puede existir aunque no haya archivos PDF o EPUB disponibles. Eliminar un archivo no elimina la información del libro ni los demás archivos. Eliminar la ficha tampoco elimina la información asociada al libro. Se puede crear una ficha nueva a partir de esos datos, pero no se recuperan las personalizaciones propias de la ficha eliminada.

La procedencia podrá indicar libro físico, Wattpad, PDF, EPUB u otra plataforma. No debe confundirse procedencia con formato de archivo.

## 3. Estados de lectura

| Estado | Significado |
|---|---|
| Pendiente | Se desea leer, pero la lectura no se ha iniciado. |
| Leyendo | Lectura iniciada y activa. |
| En pausa | Lectura detenida temporalmente, conservando progreso e historial. |
| Abandonado | Se decidió no continuar por el momento; se conservan los datos para una posible reanudación. |
| Leído | Lectura terminada tras confirmación de la persona. |

Pasar una experiencia de lectura a En pausa o Abandonado no debe borrar progreso ni fechas.

### 3.1 Estado general del libro

El estado de cada experiencia de lectura se conserva de forma independiente. El estado general que se muestra en la biblioteca se determina a partir de todos los registros del libro mediante esta prioridad:

1. **Leído:** existe al menos una experiencia terminada.
2. **Leyendo:** no existe una experiencia terminada y hay al menos una experiencia activa.
3. **En pausa:** no se cumple ninguna condición anterior y existe al menos una experiencia pausada.
4. **Abandonado:** existen experiencias y ninguna tiene un estado de prioridad superior.
5. **Pendiente:** no existe ninguna experiencia de lectura registrada.

Por tanto, el estado general puede diferir del estado de una relectura concreta. Por ejemplo, un libro con una primera lectura terminada y una relectura abandonada conserva el estado general Leído.

## 4. Inicio del registro y progreso

### 4.1 Umbral de inicio

1. Al completar cinco páginas leídas, la aplicación pregunta si se desea iniciar el registro.
2. El registro comienza solo después de la confirmación. Si se acepta, las cinco páginas iniciales se incorporan al progreso.
3. Si se rechaza, la aplicación conserva temporalmente el recorrido y vuelve a preguntar después de diez páginas adicionales desde la última pregunta. También se permite iniciar el registro manualmente.
4. La conservación temporal del recorrido previo a la confirmación deberá resolverse durante el diseño técnico.

### 4.2 Páginas lógicas estables

Las páginas lógicas estables son la referencia principal del progreso. En PDF se utiliza la paginación propia del documento. En EPUB se aprovechan referencias originales cuando existan; cuando no existan, se investigará una paginación virtual estable e independiente del tamaño de letra. La solución virtual debe validarse técnicamente y no presentarse como paginación original.

### 4.3 Criterio de página leída

Una página se considera leída cuando se llega a su final y se avanza a la siguiente. Saltar directamente a otra página no contabiliza automáticamente las páginas intermedias. Retroceder y releer una página no incrementa el número de páginas únicas dentro del mismo registro.

La última página constituye una excepción: se contabiliza como leída cuando la persona llega al final y confirma que terminó el libro. Llegar al final técnico sin confirmación no marca la lectura como terminada.

### 4.4 Conservación, pausa y abandono

La posición y el progreso se conservan automáticamente. Pausar o abandonar no elimina el progreso ni el historial. Al regresar a un libro abandonado, se puede continuar el registro anterior o iniciar una relectura independiente. Cada registro de lectura conserva su propio progreso.

No se contabilizan sesiones ni tiempo efectivo de lectura en el MVP. La duración de lectura para las estadísticas sigue definida como los días naturales entre la fecha de inicio y la fecha de finalización.
## 5. Finalización

Al alcanzar el final del libro, la aplicación pregunta si la persona terminó. El estado Leído requiere confirmación explícita. Llegar al final técnico del archivo no debe cerrar la lectura automáticamente.

## 6. Fechas y registros históricos

Se podrá añadir un libro leído antes de utilizar la aplicación o leído en otra plataforma. No se exigirá que esté presente en el dispositivo.

Las fechas podrán ser exactas o aproximadas, por ejemplo, solo el año cuando no se recuerde el día. No se deben inventar días para completar una racha histórica. Las estadísticas deben distinguir registros exactos de aproximados cuando esa diferencia afecte el cálculo.

## 7. Información del libro y ficha de recopilación

La información asociada al libro incluirá:
- Título y autor.
- Fechas de inicio y finalización de cada experiencia de lectura, cuando existan.
- Valoración individual de cada experiencia terminada y valoración general calculada como promedio de las valoraciones individuales disponibles.
- Género predominante y, si se desea, géneros secundarios.
- Frases destacadas guardadas durante la lectura, editables.
- Sinopsis existente o introducida/editada manualmente.
- Procedencia de cada experiencia de lectura.

Las notas vinculadas a fragmentos no forman parte del MVP. Se reservan para una versión posterior.

## 8. Relecturas y conteo de libros

Se utilizará el indicador **Relecturas** para registrar cuántas veces se ha vuelto a leer una obra.

Reglas aprobadas:
- La primera lectura y las relecturas son experiencias/eventos distintos asociados a la misma obra.
- Se conservarán las fechas de cada experiencia y la fecha de la última vez que se leyó.
- Las relecturas podrán aparecer como estadística independiente.
- Una obra cuenta una sola vez en el total de libros únicos terminados, aunque se haya leído muchas veces.
- Una relectura incompleta no cuenta como lectura terminada.

Ejemplo: 20 libros únicos terminados y 7 relecturas completadas siguen representando 20 libros únicos terminados; las relecturas se muestran aparte.

## 9. Estadísticas: reglas aprobadas

Se contemplan vistas mensuales y anuales, rachas y análisis de preferencias, géneros, autores y valoraciones.

| Métrica | Regla aprobada |
|---|---|
| Libros terminados por período | Se agrupan según la fecha de finalización. |
| Libros únicos terminados | Cada obra se cuenta una sola vez, aunque tenga varias lecturas. |
| Relecturas | Se muestran aparte; las incompletas no cuentan como lecturas terminadas. |
| Rachas | Se puede registrar actividad lectora fuera de la aplicación, por ejemplo leyendo en físico o en Wattpad, para mantener la racha. |
| Valoración | Cada experiencia terminada puede tener una valoración individual. La valoración general del libro es el promedio de las valoraciones individuales disponibles de experiencias terminadas. |
| Géneros | Cada libro se cuenta una sola vez; los géneros secundarios no deben multiplicar el conteo. |
| Duración de lectura | Días naturales transcurridos entre fecha de inicio y fecha de finalización; no equivale al tiempo efectivo leyendo. |

### 9.1 Detalles aún por especificar

Las reglas semánticas anteriores están aprobadas, pero faltan decisiones de cálculo y presentación:
- Cómo registrar y validar la actividad diaria externa que mantiene una racha.
- Qué ocurre con una racha cuando hay días sin actividad y cómo se muestran zonas horarias/cambio de fecha.
- Cómo computar duraciones cuando las fechas son aproximadas o incompletas.
- Cómo tratar una obra con más de un género al presentar porcentajes o distribuciones, manteniendo el conteo de cada libro una sola vez.
- Cómo tratar una relectura completada en el total de libros terminados por período: se mantiene separada del conteo de obras únicas.
- Cómo mostrar períodos sin datos y evitar precisión falsa.

## 10. Historial

El historial será una sección independiente de estadísticas. Presentará cronológicamente las experiencias y acontecimientos asociados a los libros, incluyendo primeras lecturas, relecturas, inicios, pausas, abandonos y finalizaciones, según los datos registrados.

El historial conserva el detalle de los registros; las estadísticas calculan resúmenes a partir de ellos. Los cambios de estado y los eventos de lectura no deben confundirse con el conteo de libros únicos.

## 11. Eliminación y papelera

La aplicación distinguirá:
- Eliminar un archivo digital y conservar la información asociada al libro y los demás archivos.
- Eliminar la ficha persistente sin eliminar la información que permanece asociada al libro.

Las frases, fechas, experiencias de lectura, relecturas, resaltados, marcadores y demás información asociada al libro no deben desaparecer por eliminar la ficha. Se podrá crear una ficha nueva a partir de los datos conservados, pero no se recuperarán automáticamente las personalizaciones propias de la ficha eliminada. La eliminación de archivo y ficha son operaciones independientes.

Los elementos enviados a la papelera única serán recuperables durante 30 días naturales desde su eliminación. Se permite el vaciado manual. Los elementos eliminados continúan incluidos en estadísticas e historial, aunque deben distinguirse visualmente de los elementos activos de la biblioteca.

Al eliminar un libro completo, se envían a la papelera el libro y los elementos asociados: archivos digitales, fichas, registros de lectura, frases, resaltados, marcadores, valoraciones e información histórica. Al restaurarlo, se recupera el conjunto que estaba asociado en el momento de la eliminación; los elementos que ya estaban individualmente en la papelera permanecen allí. Si se detecta un conflicto durante la restauración, se informa a la persona y se permite revisar el caso antes de completarla, sin reemplazos automáticos.

Eliminar un archivo o una ficha de forma individual no elimina el libro ni los demás datos asociados. Las personalizaciones de una ficha se conservan mientras esta permanezca en la papelera.

## 12. Copias de seguridad

Se aprueban copias manuales y automáticas, guardadas localmente y protegidas mediante un mecanismo reforzado que se definirá en la etapa técnica. La frecuencia de las copias automáticas será configurable; las opciones y el comportamiento ante una ejecución no realizada quedan pendientes de especificación.

Las copias incluyen los datos de la aplicación: libros y metadatos, fichas y personalizaciones, experiencias de lectura, estadísticas, historial, frases, resaltados, marcadores y valoraciones. No incluyen los archivos PDF/EPUB importados. Por tanto, al restaurar una copia se recupera la información de la aplicación, pero los documentos excluidos deberán importarse nuevamente.

Guardar las copias solo en el dispositivo no protege frente a pérdida, robo o avería de este. La posibilidad de exportarlas a otra ubicación queda pendiente de evaluación.

## 13. Exportación

Las fichas literarias y las estadísticas se podrán exportar como imágenes a la galería y compartir mediante otras aplicaciones. Quedan pendientes los tamaños, las plantillas, los campos opcionales y los formatos de imagen.
