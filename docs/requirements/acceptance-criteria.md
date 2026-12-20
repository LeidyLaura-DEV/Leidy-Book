# Criterios de aceptación y flujos principales del MVP

> **Estado:** estructura y nivel de detalle aprobados en Sprint 0, Día 5.  
> **Alcance:** MVP de lectura y estadísticas de Leidy-Book.  
> **Relación:** complementa los requisitos funcionales; no selecciona tecnologías ni resuelve decisiones técnicas pendientes.

## 1. Cómo utilizar estos criterios

Los criterios deben poder comprobarse mediante resultados observables. Para cada caso se documentan las condiciones previas, la acción, el resultado esperado y, cuando corresponda, las alternativas, errores, persistencia y comportamiento offline.

Los criterios describen qué debe hacer el producto, no cómo implementarlo. Si una capacidad depende de una decisión técnica todavía abierta, se conserva esa dependencia como pendiente y no se simula una certeza.

## 2. Flujos principales aprobados

### FL-01 — Importar o registrar un libro (`import`)

**Objetivo:** incorporar una obra a la biblioteca, con o sin archivo digital.

**Recorrido principal:**
1. La persona inicia la incorporación de un libro.
2. Puede registrar sus datos bibliográficos y crear su ficha.
3. Puede añadir uno o varios archivos PDF/EPUB compatibles, o guardar el libro sin archivo.
4. La aplicación conserva la información del libro y muestra el resultado en la biblioteca.

**Criterios de aceptación:**
- Se puede crear un libro sin importar un archivo.
- Se pueden asociar varios archivos digitales a un mismo libro.
- Los metadatos mínimos no exigen ISBN, editorial ni año.
- Un archivo añadido no sustituye ni elimina los datos del libro.
- Los errores de importación se comunican sin perder la ficha ni otros archivos ya asociados.
- La agrupación de ediciones o su registro como libros independientes respeta la elección de la persona; los libros independientes no comparten automáticamente sus datos asociados.

### FL-02 — Abrir, leer y reanudar (`reading`)

**Objetivo:** leer un archivo compatible y recuperar el contexto de lectura.

**Recorrido principal:**
1. La persona abre un libro desde la biblioteca.
2. Selecciona uno de sus archivos disponibles, si hay más de uno.
3. Navega por el contenido y puede cerrar el lector.
4. Al volver, la aplicación recupera la posición y el progreso conservados.

**Criterios de aceptación:**
- PDF conserva su paginación propia y permite desplazamiento vertical u horizontal.
- EPUB permite redistribuir el texto y ajustar el tamaño de letra.
- La referencia principal del progreso son páginas lógicas estables, no pantallas físicas.
- Los saltos de páginas no marcan automáticamente como leídas las páginas intermedias.
- El retroceso y la relectura no duplican páginas únicas dentro de una experiencia.
- La posición y el progreso se conservan automáticamente y se recuperan al reabrir.
- La aplicación informa cuando un archivo no puede abrirse o una capacidad no está disponible para ese formato.
- En EPUB sin referencias originales de página, la solución de paginación virtual estable queda sujeta a investigación y validación técnica; no se promete una implementación antes de probarla.

### FL-03 — Iniciar y gestionar experiencias de lectura (`tracking`)

**Objetivo:** registrar primeras lecturas y relecturas con progreso e historial independientes.

**Recorrido principal:**
1. La lectura alcanza cinco páginas contabilizables.
2. La aplicación pregunta si se desea iniciar un registro.
3. Si se acepta, el registro incluye las cinco páginas recorridas.
4. Si se rechaza, la aplicación vuelve a preguntar tras diez páginas adicionales desde la pregunta anterior.
5. La persona puede iniciar un registro manualmente.
6. Puede pausar, abandonar o reanudar; al volver a un libro abandonado puede continuar el registro anterior o iniciar una relectura independiente.

**Criterios de aceptación:**
- No se crea el registro automáticamente sin la confirmación solicitada, salvo inicio manual.
- Rechazar la pregunta no descarta el recorrido temporal necesario para volver a preguntar.
- Pausar o abandonar conserva progreso e historial.
- Cada experiencia mantiene sus fechas, procedencia, progreso, estado e historial propios.
- No se contabilizan sesiones ni tiempo efectivo de lectura en el MVP.
- La duración estadística se calcula en días naturales entre inicio y finalización.
- El estado general del libro respeta la prioridad aprobada: Leído > Leyendo > En pausa > Abandonado; los estados individuales siguen consultables.

### FL-04 — Utilizar herramientas del lector (`tools`)

**Objetivo:** conservar contenido relevante durante la lectura.

**Recorrido principal:** seleccionar texto cuando el formato lo permita y guardar una frase, aplicar un resaltado o crear un marcador.

**Criterios de aceptación:**
- Las frases, resaltados y marcadores se asocian al libro.
- Cuando sea posible, se conserva referencia al archivo y a la ubicación de origen.
- Los colores de resaltado son configurables y pueden identificarse mediante nombres.
- Un marcador de posición de lectura no se confunde con los marcadores personales.
- La eliminación de un archivo no elimina frases, resaltados ni marcadores asociados al libro.
- Si el formato o documento no permite seleccionar texto, la aplicación comunica esa limitación.
- Las notas vinculadas a fragmentos no forman parte de este flujo del MVP.

### FL-05 — Finalizar y valorar (`finish`)

**Objetivo:** confirmar el final de una experiencia de lectura y registrar su valoración.

**Recorrido principal:**
1. La persona llega al final del archivo.
2. La aplicación solicita confirmación de que terminó el libro.
3. Tras confirmar, registra la finalización y permite valorar esa experiencia.

**Criterios de aceptación:**
- Llegar al final técnico del archivo no marca por sí solo el libro como terminado.
- La última página se contabiliza como leída al confirmar la finalización.
- Sin confirmación, la experiencia no pasa al estado Leído.
- Cada experiencia terminada puede conservar su valoración individual.
- La valoración general del libro se calcula como promedio de las valoraciones individuales disponibles de experiencias terminadas.
- Una relectura terminada no incrementa el conteo de libros únicos.

### FL-06 — Consultar y buscar en biblioteca (`library`)

**Objetivo:** localizar libros y consultar la información asociada.

**Recorrido principal:** abrir la biblioteca, buscar por título o autor, ordenar los resultados y entrar en la información del libro.

**Criterios de aceptación:**
- La búsqueda inicial se limita a libros de la biblioteca y contempla título y autor.
- Se puede ordenar por título, autor o fecha de incorporación, en orden ascendente o descendente.
- Se puede consultar la información del libro aunque no exista una ficha de recopilación o archivo digital, de acuerdo con las reglas de persistencia aprobadas.
- Se pueden consultar por separado las experiencias de lectura y sus estados.
- La búsqueda global de frases, resaltados, marcadores y otros contenidos no forma parte del MVP.

### FL-07 — Eliminar y restaurar (`trash`)

**Objetivo:** gestionar eliminaciones sin perder información por operaciones independientes.

**Recorrido principal:** enviar un archivo, ficha o libro a la papelera; revisar el elemento; restaurarlo o dejar que expire.

**Criterios de aceptación:**
- La papelera es única y distingue libros, fichas y archivos.
- Cada elemento permanece recuperable durante 30 días naturales desde su eliminación; también existe vaciado manual.
- Eliminar un archivo no elimina el libro ni sus otros archivos o información asociada.
- Eliminar una ficha conserva sus personalizaciones mientras permanezca en la papelera.
- Eliminar un libro completo envía a la papelera el conjunto asociado en ese momento.
- Restaurar un libro recupera el conjunto asociado al eliminarlo, pero no recupera elementos que ya estaban individualmente en la papelera.
- Los conflictos se notifican y se pueden revisar antes de completar la restauración; no hay reemplazo automático.
- Los elementos en papelera continúan incluidos en estadísticas e historial y se distinguen visualmente de los activos.
- Restaurar no duplica registros ni altera los resultados históricos.

### FL-08 — Crear y restaurar copias (`backup`)

**Objetivo:** proteger y recuperar los datos de la aplicación.

**Recorrido principal:** crear una copia manual o esperar a una copia automática configurada; posteriormente seleccionar una copia y restaurarla.

**Criterios de aceptación:**
- Se contemplan copias manuales y automáticas con frecuencia configurable.
- Las copias se guardan localmente y deben cumplir el requisito aprobado de protección reforzada.
- Incluyen datos de la aplicación: libros y metadatos, fichas y personalizaciones, registros, estadísticas, historial, frases, resaltados, marcadores y valoraciones.
- Excluyen archivos PDF/EPUB importados; tras recuperar una copia, esos documentos deben importarse nuevamente.
- La restauración debe validar la integridad de la copia y comunicar errores o interrupciones.
- El formato, la validación concreta, el mecanismo de protección y la posible exportación a otra ubicación siguen pendientes de especificación o evaluación técnica.

### FL-09 — Consultar estadísticas e historial (`stats`)

**Objetivo:** consultar resúmenes y cronología sin confundir sus propósitos.

**Recorrido principal:** abrir Estadísticas para consultar métricas y períodos, o Historial para revisar acontecimientos y experiencias de lectura.

**Criterios de aceptación:**
- Estadísticas e Historial son secciones independientes y relacionadas.
- Estadísticas presenta resúmenes, métricas y tendencias; Historial presenta una cronología de experiencias y acontecimientos.
- Los libros únicos se cuentan una sola vez aunque tengan varias experiencias de lectura.
- Las relecturas incompletas no cuentan como lecturas terminadas.
- Los libros terminados se asignan al período según su fecha de finalización.
- La duración se expresa en días naturales entre inicio y finalización, no como tiempo efectivo de lectura.
- Los elementos en papelera permanecen incluidos en los resultados, identificados como eliminados.
- No se inventan fechas ni precisión para completar registros históricos aproximados.
- Los detalles pendientes de rachas, fechas aproximadas, distribución de géneros y presentación de relecturas por período deben respetar las decisiones abiertas.

## 3. Navegación inicial relacionada con los flujos

Áreas principales del MVP:
- Biblioteca.
- Estadísticas.
- Historial.
- Papelera.
- Ajustes.

La búsqueda está disponible en la zona superior derecha y se limita a la biblioteca, por título y autor. Escritura y Preparación de publicaciones pueden mostrarse como áreas futuras con la etiqueta «Próximamente», pero no deben presentarse como funcionalidad disponible.

Este mapa es inicial. No define todavía todas las pantallas, rutas secundarias, wireframes ni componentes visuales.

## 4. Fuera del alcance del MVP

No forman parte de estos flujos del MVP:
- Notas vinculadas a fragmentos ni espacio independiente de notas/escritura.
- TTS/lectura en voz alta.
- Animaciones configurables de cambio de página.
- Taller de publicaciones y publicación automática en redes.
- OCR para PDF escaneados.

La exclusión del MVP no implica necesariamente que una capacidad haya sido descartada para siempre.

## 5. Dependencias y decisiones que siguen abiertas

Los criterios anteriores no cierran decisiones que requieren investigación o definición adicional, entre ellas:
- Paginación virtual estable para EPUB que no incluya referencias originales.
- Compatibilidad concreta con variantes de PDF y EPUB.
- Cálculo de rachas, tratamiento de fechas aproximadas y presentación de estadísticas pendientes.
- Criterios concretos de resolución de conflictos de restauración.
- Formato, integridad, interrupciones y protección técnica de copias de seguridad.
- Posibilidad de exportar copias locales a otra ubicación.
- Detalle de pantallas, rutas, accesibilidad e identidad visual.
