# Requisitos funcionales

Este documento consolida las capacidades funcionales conocidas. Los detalles específicos se desarrollan en los documentos de cada área.

## 1. Estados

- **Aprobado:** comportamiento acordado.
- **Parcial:** capacidad acordada, pero faltan reglas o detalles.
- **Pendiente:** no debe considerarse cerrado hasta decidirlo.
- **Fuera del MVP:** capacidad prevista para una versión posterior o no incluida en la primera versión.

## 2. Biblioteca y lectura

| ID | Requisito | Estado |
|---|---|---|
| RF-LEC-01 | Importar archivos locales PDF y EPUB. | MVP |
| RF-LEC-02 | Mostrar una biblioteca de libros importados. | MVP |
| RF-LEC-03 | Buscar por título o autor. | MVP |
| RF-LEC-04 | Ordenar por título, autor o fecha de incorporación, ascendente o descendente. | MVP |
| RF-LEC-05 | Conservar metadatos como título, autor y género, sin exigir ISBN, editorial ni año. | MVP |
| RF-LEC-06 | Seleccionar texto y guardar frases o resaltarlo, cuando el formato lo permita. | MVP |
| RF-LEC-07 | Configurar colores de resaltado y asignarles nombres. | MVP |
| RF-LEC-08 | Crear marcadores para recordar el punto de lectura o señalar una página especial. | MVP |
| RF-LEC-09 | Usar lectura en voz alta cuando sea compatible con el dispositivo. | Fuera del MVP |
| RF-LEC-10 | Ajustar tamaño de letra en formatos que lo permitan, principalmente EPUB. | MVP |
| RF-LEC-11 | Elegir animación de paso de página. | Fuera del MVP |
| RF-LEC-12 | Navegar por PDF con desplazamiento vertical u horizontal. | MVP |
| RF-LEC-13 | Cargar contenido visible, preparar contenido cercano y atender saltos distantes bajo demanda. | MVP |
| RF-LEC-14 | Aplicar OCR a PDF escaneados. | Fuera del MVP |

Detalles: [Lectura y biblioteca](../features/reading-and-library.md).

## 3. Estadísticas e historial

| ID | Requisito | Estado |
|---|---|---|
| RF-EST-01 | Asociar la información de una obra a un libro aunque no exista un archivo digital local. | MVP |
| RF-EST-02 | Registrar libros leídos con anterioridad o en papel, Wattpad u otra plataforma. | MVP |
| RF-EST-03 | Indicar procedencia de cada experiencia de lectura: físico, Wattpad, PDF, EPUB u otra. | MVP |
| RF-EST-04 | Usar estados Pendiente, Leyendo, En pausa, Abandonado y Leído. | MVP |
| RF-EST-05 | Al alcanzar cinco páginas leídas, preguntar si se desea iniciar el registro; iniciarlo solo tras confirmación. Si se rechaza, volver a preguntar tras diez páginas adicionales y permitir inicio manual. | MVP |
| RF-EST-06 | Al llegar al final, preguntar si se terminó; requerir confirmación para marcar Leído. La última página se contabiliza como leída únicamente cuando se confirma la finalización. | MVP |
| RF-EST-07 | Presentar en la ficha persistente información del libro, incluidas título, autor, fechas, valoración general, género predominante, frases y sinopsis. | MVP |
| RF-EST-08 | Permitir editar frases guardadas y sinopsis. | MVP |
| RF-EST-09 | Registrar fechas históricas exactas o aproximadas. | MVP |
| RF-EST-10 | Registrar relecturas sin duplicar el total de libros únicos terminados. | MVP |
| RF-EST-11 | Mostrar estadísticas mensuales y anuales, rachas, preferencias, géneros y autores. | MVP; reglas de cálculo definidas en este documento |
| RF-EST-12 | Exportar fichas literarias como imágenes a la galería. | MVP |
| RF-EST-13 | Exportar estadísticas como imágenes. | MVP; plantillas y formatos visuales pendientes |
| RF-EST-14 | Ofrecer una sección de historial cronológico independiente de la sección de estadísticas. | MVP |\n| RF-EST-15 | Mantener páginas lógicas estables como referencia principal del progreso; contabilizar una página al llegar a su final y avanzar, sin contar saltos intermedios ni duplicar páginas releídas dentro del mismo registro. | MVP |\n| RF-EST-16 | Conservar automáticamente la posición y el progreso; al pausar o abandonar, mantener progreso e historial y permitir continuar el registro anterior o iniciar una relectura independiente. | MVP |\n| RF-EST-17 | No contabilizar sesiones ni tiempo efectivo de lectura en el MVP. | MVP |

### 3.1 Reglas de seguimiento de lectura aprobadas\n\n1. Las páginas lógicas estables son la referencia principal del progreso. En PDF se utiliza la paginación del documento; en EPUB se aprovechan referencias originales cuando existan y se investigará paginación virtual estable cuando no existan.\n2. Una página cuenta como leída cuando se llega a su final y se avanza a la siguiente. Los saltos no contabilizan automáticamente páginas intermedias.\n3. Retroceder y releer una página no incrementa el número de páginas únicas dentro del mismo registro.\n4. Al completar cinco páginas, se pregunta si se desea iniciar el registro. Si se acepta, se incluyen esas cinco páginas. Si se rechaza, se vuelve a preguntar tras diez páginas adicionales; también se permite iniciar manualmente.\n5. Al llegar al final técnico del archivo se solicita confirmación. La última página se contabiliza como leída si se confirma que el libro se terminó. Sin confirmación, el libro no pasa a Leído.\n6. El progreso y la posición se conservan automáticamente. Pausar o abandonar no elimina el progreso ni el historial. Al regresar a un libro abandonado se puede continuar el registro anterior o crear una relectura independiente.\n7. No se contabilizan sesiones ni tiempo efectivo de lectura en el MVP. La duración estadística aprobada sigue siendo la diferencia en días naturales entre inicio y finalización.\n\n## 3.2 Reglas estadísticas aprobadas

1. Los libros terminados se asignan al período según su **fecha de finalización**.
2. Una obra cuenta una sola vez en el total de libros únicos terminados, aunque tenga varias experiencias de lectura.
3. Una relectura incompleta no cuenta como una lectura terminada.
4. La racha puede mantenerse registrando actividad lectora realizada en un libro físico, Wattpad u otra procedencia, aunque no se haya leído dentro del lector de Leidy-Book.
5. Solo los libros terminados se incluyen en los cálculos de valoración.
6. Cada libro se cuenta una sola vez al calcular estadísticas por género; los géneros secundarios no deben multiplicar el conteo del libro.
7. La duración de lectura se calcula mediante los días naturales transcurridos entre la fecha de inicio y la fecha de finalización. No representa tiempo efectivo dedicado a leer.

Las reglas anteriores definen el significado de las métricas. Todavía deben especificarse detalles de cálculo de rachas, fechas aproximadas, límites de período y presentación de datos incompletos. En particular, no se deben inventar fechas para completar rachas históricas.

Detalles: [Estadísticas y diario](../features/reading-statistics.md).

## 3.3 Modelo conceptual aprobado en Sprint 0, Día 3

1. Un libro puede tener varios archivos digitales asociados.
2. La persona decide si distintas ediciones se agrupan bajo un mismo libro o se registran como libros independientes. Si se separan, sus registros de lectura, frases, resaltados, marcadores y valoraciones son independientes.
3. Cada experiencia de lectura conserva sus propias fechas, procedencia, progreso, estado e historial.
4. El estado general del libro se determina a partir de sus experiencias de lectura mediante esta prioridad: **Leído > Leyendo > En pausa > Abandonado**. El estado general puede diferir del estado de una relectura concreta. Si no hay experiencias registradas, el estado general será Pendiente.
5. Frases, resaltados y marcadores se asocian al libro y, cuando sea posible, conservan referencia al archivo y a la ubicación de origen. Eliminar el archivo no elimina estos elementos.
6. La ficha de recopilación es un documento persistente independiente de los datos del libro. Puede eliminarse y crearse de nuevo a partir de los datos conservados; la nueva ficha no recupera las personalizaciones propias de la ficha eliminada.
7. Cada experiencia de lectura terminada puede tener una valoración individual. La valoración general del libro se calcula como el promedio de las valoraciones individuales de las experiencias terminadas que tengan valoración.

## 4. Escritura

| ID | Requisito | Estado |
|---|---|---|
| RF-ESC-01 | Ofrecer un espacio de notas personales. | Fuera del MVP |
| RF-ESC-02 | Organizar notas mediante carpetas o temas. | Fuera del MVP |
| RF-ESC-03 | Ofrecer una modalidad de proyectos de escritura. | Fuera del MVP |
| RF-ESC-04 | Organizar proyectos como novelas mediante borradores y capítulos. | Fuera del MVP |
| RF-ESC-05 | Guardar automáticamente para reducir pérdidas ante cierres inesperados. | Fuera del MVP |
| RF-ESC-06 | Incluir historial avanzado de versiones. | Pospuesto / no prioritario |

Las notas vinculadas a fragmentos del lector también quedan fuera del MVP y se reservan para una versión posterior.

Detalles: [Espacio de escritura](../features/writing.md).

## 5. Preparación de publicaciones

| ID | Requisito | Estado |
|---|---|---|
| RF-PUB-01 | Preparar contenido destinado a Instagram y Facebook. | Fuera del MVP |
| RF-PUB-02 | Contemplar reseñas, citas, reflexiones y carruseles. | Fuera del MVP |
| RF-PUB-03 | Guardar borradores y organizarlos por tema. | Fuera del MVP |
| RF-PUB-04 | Aplicar diseños y exportar resultados. | Fuera del MVP |
| RF-PUB-05 | Publicar automáticamente en redes sociales. | Fuera del MVP y no comprometido para etapas posteriores |

Detalles: [Taller de publicaciones](../features/publication-workspace.md).

## 6. Datos, privacidad y organización

| ID | Requisito | Estado |
|---|---|---|
| RF-DAT-01 | Almacenar localmente los datos principales. | MVP |
| RF-DAT-02 | Disponer de un mecanismo de copia de seguridad. | MVP; mecanismo pendiente |
| RF-DAT-03 | Disponer de una papelera dentro de la aplicación. | MVP |
| RF-DAT-04 | Mantener recuperables durante 30 días los elementos enviados a papelera. | MVP |
| RF-DAT-05 | Distinguir entre eliminar un archivo digital y eliminar la ficha de recopilación. | MVP |
| RF-DAT-06 | Eliminar un archivo sin eliminar la información asociada al libro. | MVP |
| RF-DAT-07 | Eliminar la ficha de recopilación sin eliminar la información que permanece asociada al libro. | MVP |
| RF-DAT-08 | Enviar libros completos, fichas y archivos eliminados a una papelera única, diferenciándolos por tipo y relaciones. | MVP |
| RF-DAT-09 | Permitir restaurar los elementos de la papelera durante 30 días naturales desde su eliminación y ofrecer vaciado manual. | MVP |
| RF-DAT-10 | Restaurar un libro junto con el conjunto de elementos que tenía asociados al eliminarse, sin recuperar elementos que ya estaban individualmente en la papelera. | MVP |
| RF-DAT-11 | Mantener los elementos eliminados incluidos en las estadísticas y el historial. | MVP |
| RF-DAT-12 | Avisar y permitir revisar los conflictos antes de completar una restauración. | MVP |
| RF-DAT-13 | Crear copias de seguridad manuales y automáticas, con frecuencia automática configurable. | MVP |
| RF-DAT-14 | Incluir en las copias los datos de la aplicación y excluir los archivos PDF/EPUB importados. | MVP |
| RF-DAT-15 | Guardar las copias localmente y aplicar protección reforzada; el mecanismo técnico queda pendiente. | MVP |

### 6.1 Reglas aprobadas de papelera y copias de seguridad

1. Los libros completos, las fichas y los archivos se envían a una papelera única, con tipo y relaciones identificables.
2. Cada elemento permanece recuperable durante 30 días naturales desde su eliminación. También se permite el vaciado manual.
3. Eliminar un archivo no elimina el libro, sus otros archivos ni la información asociada. Eliminar una ficha no elimina los datos del libro y conserva sus personalizaciones mientras permanezca en la papelera.
4. Eliminar un libro completo envía a la papelera el libro y sus archivos, fichas, registros de lectura, frases, resaltados, marcadores, valoraciones e información histórica asociada.
5. Al restaurar un libro se recupera el conjunto que estaba asociado a él en el momento de su eliminación. Los elementos que ya estaban individualmente en la papelera antes de eliminar el libro permanecen allí.
6. Los elementos en papelera continúan incluidos en estadísticas e historial. La interfaz debe distinguirlos de los elementos activos de la biblioteca. Restaurarlos no debe duplicar registros ni alterar sus resultados históricos.
7. Los conflictos detectados durante una restauración deben notificarse y revisarse antes de completarla. No se reemplaza información automáticamente.
8. Se contemplan copias manuales y automáticas, guardadas localmente, con frecuencia automática configurable y protección reforzada.
9. Las copias incluyen los datos de la aplicación (libros y metadatos, fichas y personalizaciones, registros, estadísticas, historial, frases, resaltados, marcadores y valoraciones), pero excluyen los archivos PDF/EPUB importados. Tras recuperar una copia, los documentos excluidos deberán importarse de nuevo.
10. La protección reforzada es un requisito aprobado; el mecanismo técnico aún no está elegido. El almacenamiento local por sí solo no protege frente a pérdida, robo o avería del dispositivo.

## 7. Navegación y preferencias

- Menú lateral desplegable desde la izquierda. **Aprobado; alcance de navegación pendiente de detalle.**
- Barra de búsqueda en la zona superior derecha. **Aprobado.**
- Tema claro y tema oscuro. **Aprobado.**
- Idioma inicial español. **Aprobado.**
- Organización exacta de estanterías, filtros y listas predefinidas. **Pendiente.**

## 8. Criterios generales de aceptación

Los criterios de aceptación del MVP se documentarán con nivel detallado. Para cada flujo y capacidad relevante deben indicar, según corresponda:

- Condiciones previas y datos necesarios.
- Acción o secuencia que realiza la persona.
- Resultado observable esperado.
- Estados alternativos, cancelaciones y decisiones de confirmación.
- Validaciones, errores y conflictos que deben comunicarse.
- Persistencia de datos y recuperación tras interrupciones.
- Comportamiento sin conexión cuando la función forme parte del uso offline-first.
- Condiciones verificables para determinar si el flujo se completó correctamente.

Los criterios describen el comportamiento del producto, no una solución técnica. Las decisiones técnicas pendientes —por ejemplo, paginación virtual EPUB, formato de copias y mecanismo de protección— no deben darse por resueltas mediante estos criterios.

Los nueve flujos principales que deben quedar cubiertos son: importar o registrar un libro (`import`); abrir, leer y reanudar (`reading`); iniciar y gestionar experiencias de lectura (`tracking`); utilizar frases, resaltados y marcadores (`tools`); finalizar y valorar (`finish`); consultar y buscar en biblioteca (`library`); eliminar y restaurar (`trash`); crear y recuperar copias (`backup`); consultar estadísticas e historial (`stats`).

La descripción operativa y sus criterios verificables se mantienen en [Criterios de aceptación y flujos del MVP](acceptance-criteria.md).
