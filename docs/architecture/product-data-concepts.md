# Conceptos y relaciones de datos del producto

## 1. Propósito

Define conceptos del dominio para evitar confusiones entre la obra, la ficha de recopilación, los archivos del dispositivo y los eventos de lectura.

No establece un esquema de base de datos, tablas, clases, lenguaje ni tecnología. Esas decisiones pertenecen a una etapa técnica posterior.

## 2. Conceptos principales

### Libro u obra
Representa la obra en la biblioteca personal y es el referente al que se asocia la información recopilada: metadatos, experiencias de lectura, frases, marcadores y otros datos. La información del libro no depende de que exista una ficha de presentación ni un archivo digital.

### Ficha de recopilación
Es un documento persistente que reúne y presenta información asociada al libro. No es la propietaria exclusiva de esos datos y puede conservar personalizaciones propias. Si se elimina, la información del libro permanece. Se puede crear una ficha nueva a partir de los datos conservados, pero no se recuperan automáticamente las personalizaciones de la ficha eliminada.

### Archivo digital
Es el documento concreto importado desde el dispositivo, inicialmente PDF o EPUB. Puede estar disponible, faltar o eliminarse sin que eso implique eliminar el libro ni la información asociada a él.

### Procedencia
Indica dónde o en qué soporte se realizó una experiencia de lectura: físico, Wattpad, PDF, EPUB u otra plataforma. No debe confundirse con el formato del archivo almacenado.

### Estado de una experiencia de lectura
Describe la situación de un registro concreto: Pendiente, Leyendo, En pausa, Abandonado o Leído. Cada experiencia conserva su propio estado.

### Estado general del libro
Se calcula a partir de todos los registros del libro con esta prioridad: Leído > Leyendo > En pausa > Abandonado. Si no existe ningún registro, el estado general es Pendiente. Puede diferir del estado de la experiencia más reciente o de una relectura activa.

### Evento o experiencia de lectura
Representa una experiencia de lectura asociada a una obra, con fechas, procedencia y progreso. Permite registrar primeras lecturas y relecturas sin crear libros duplicados.

### Relectura
Es una nueva experiencia de lectura de una obra ya leída. Se asocia al mismo libro y se registra de forma independiente para conservar fechas, procedencia, progreso, estado, historial y valoración individual, sin incrementar el total de libros únicos terminados.

### Frase destacada
Fragmento guardado durante la lectura. Debe conservar su relación con la obra y, cuando sea posible, la ubicación de origen. Puede consultarse y editarse desde el espacio de información del libro. Forma parte del MVP.

### Resaltado
Marca visual asociada a un fragmento del contenido, con color configurable y nombre. Forma parte del MVP.

### Nota
Texto creado por la persona. Las notas vinculadas a fragmentos y el espacio independiente de notas se reservan para versiones posteriores; no forman parte del MVP.

### Marcador
Referencia a una posición del documento. Se contemplan el punto de reanudación y los marcadores personales para páginas especiales. Forma parte del MVP.

### Proyecto de escritura
Conjunto organizado de textos, capítulos y borradores que pertenecen a un trabajo de escritura. Fuera del MVP.

### Publicación en preparación
Contenido creado para una pieza literaria o publicación social. Puede ser reseña, cita, reflexión o carrusel, y permanece como borrador hasta que la persona lo exporte o comparta. Fuera del MVP.

## 3. Relaciones fundamentales

- Una obra puede existir sin archivo digital.
- Un libro puede tener varios archivos digitales asociados.
- La persona decide si distintas ediciones se agrupan bajo un mismo libro o se registran como libros independientes. Las ediciones separadas mantienen independientes sus experiencias, frases, resaltados, marcadores y valoraciones.
- La ficha de recopilación presenta información asociada a la obra, pero no es su propietaria exclusiva.
- Eliminar un archivo digital no elimina la obra ni la información asociada.
- Eliminar la ficha de recopilación no elimina la obra ni su información; la ficha puede regenerarse.
- Frases, resaltados y marcadores se relacionan con el libro y, cuando sea posible, conservan referencia al archivo y a la ubicación de origen. Si se elimina el archivo, estos elementos permanecen asociados al libro.
- Cada experiencia de lectura conserva fechas, procedencia, progreso, estado e historial propios.
- Cada experiencia terminada puede tener valoración individual; la valoración general del libro es el promedio de las valoraciones individuales disponibles de experiencias terminadas.
- Una obra puede tener una primera experiencia de lectura y varias relecturas.
- Las relecturas no duplican el conteo de obras únicas terminadas.
- Estadísticas e historial son secciones independientes que consultan los registros asociados a las obras.

## 4. Eliminación, papelera y restauración

La aplicación distingue entre eliminar un archivo digital, eliminar una ficha de recopilación y eliminar un libro completo. La eliminación de un archivo o ficha es independiente y no elimina el libro ni los demás datos asociados.

Los libros, fichas y archivos eliminados se gestionan en una papelera única, diferenciados por tipo y relaciones. Permanecen recuperables durante 30 días naturales desde la eliminación y también se permite el vaciado manual.

Al eliminar un libro completo se envían a la papelera el libro y sus elementos asociados: archivos, fichas, registros de lectura, frases, resaltados, marcadores, valoraciones e información histórica. La restauración recupera el conjunto asociado al libro en el momento de eliminarlo. Los elementos que ya estaban individualmente en la papelera antes de esa eliminación permanecen allí.

Los elementos en papelera siguen incluidos en estadísticas e historial, aunque deben distinguirse de los elementos activos de la biblioteca. La restauración no debe duplicar registros ni alterar resultados históricos.

Si se detecta un conflicto al restaurar, la aplicación debe avisar y permitir revisar el caso antes de completar la operación. No se reemplaza información automáticamente.

## 5. Reglas de integridad

La aplicación debe distinguir al menos estas operaciones:
1. Eliminar el archivo digital y conservar la obra y sus datos.
2. Eliminar la ficha de recopilación y conservar la obra y sus datos.

Estas operaciones son independientes. Eliminar una no debe ejecutar automáticamente la otra.

Los elementos enviados a papelera permanecerán recuperables durante 30 días. La política de papelera, restauración y eliminación definitiva debe respetar la independencia entre obra, ficha y archivo. La eliminación definitiva de la obra como dato del dominio no queda definida por la decisión de eliminar su ficha.

## 5. Reglas de integridad

- No duplicar obras solo porque una persona tenga el mismo libro en PDF y en físico.
- No contar una relectura como un nuevo libro único.
- No perder referencias de frases o resaltados cuando se elimina un archivo si la obra permanece.
- No perder información de la obra cuando se elimina la ficha de recopilación.
- Diferenciar fechas exactas de fechas aproximadas.
- Evitar estadísticas con precisión que los datos no permiten sostener.

## 6. Copias de seguridad

Se aprueban copias manuales y automáticas, guardadas localmente, con frecuencia automática configurable y protección reforzada. El contenido incluye los datos de la aplicación —libros y metadatos, fichas y personalizaciones, registros, estadísticas, historial, frases, resaltados, marcadores y valoraciones— y excluye los archivos PDF/EPUB importados. Los archivos excluidos deberán importarse nuevamente después de recuperar una copia.

El mecanismo técnico de protección queda pendiente. El almacenamiento local por sí solo no protege frente a pérdida, robo o avería del dispositivo; la posibilidad de exportar copias a otra ubicación queda pendiente de evaluación.

## 7. Pendientes

- Reglas de identificación de duplicados y criterios prácticos para decidir si una edición se agrupa o separa.
- Política detallada de papelera, restauración y expiración de archivos y fichas.
- Registro de actividad externa para rachas.
- Tratamiento de fechas aproximadas en métricas.
- Campos mínimos y opcionales de cada concepto.
- Estrategia de respaldo y restauración.
