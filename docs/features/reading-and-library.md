# Lectura y biblioteca

## 1. Objetivo

La biblioteca y el lector son el núcleo del MVP. Deben permitir incorporar libros desde el dispositivo, encontrarlos fácilmente y leerlos con controles adecuados al formato.

## 2. Biblioteca

### 2.1 Importación
- Formatos iniciales: PDF y EPUB.
- Los libros se importan desde archivos disponibles en el dispositivo.
- La información del libro puede existir aunque el archivo no esté importado o deje de estar disponible.

### 2.2 Información
La información asociada al libro puede conservar título, autor, género y otros metadatos útiles. No se exigirán ISBN, editorial ni año en el alcance acordado.

El libro, la ficha de recopilación y el archivo digital son conceptos distintos. La ficha presenta de forma organizada la información del libro; no es la propietaria exclusiva de esa información. Eliminar la ficha no elimina los datos que siguen asociados al libro. Eliminar el archivo tampoco elimina esos datos.

### 2.3 Archivos y ediciones

- Un libro puede tener varios archivos digitales asociados, incluidos archivos PDF y EPUB.
- La persona decide si distintas ediciones de una misma obra se agrupan bajo un mismo libro o se registran como libros independientes.
- Cuando las ediciones se registran como libros independientes, sus datos y elementos asociados se mantienen separados: experiencias de lectura, frases, resaltados, marcadores y valoraciones.
- Eliminar un archivo no elimina el libro ni los demás archivos asociados.

### 2.4 Búsqueda y ordenación
- Buscar por título o autor.
- Ordenar por título, autor o fecha de incorporación.
- Permitir orden ascendente y descendente.

### 2.5 Estanterías y listas
Está aprobada la existencia de una biblioteca. La organización definitiva en estanterías, filtros automáticos y listas personalizadas sigue pendiente.

## 3. Experiencia del lector

### 3.1 Diferencias entre formatos

**EPUB**
- El texto puede redistribuirse según tamaño de letra y preferencias visuales.
- El ajuste de tamaño de letra tiene especial relevancia.
- Se desea una paginación lógica que no cambie su identidad al modificar el tamaño de letra, siguiendo como referencia la experiencia de UB Reader.
- Los EPUB pueden incluir referencias a páginas originales, pero no debe suponerse que todos las contienen. Cuando no existan, se deberá evaluar técnicamente una paginación virtual estable.

**PDF**
- Conserva una disposición fija de página.
- Debe permitir desplazamiento vertical u horizontal, útil también para documentos con viñetas o páginas apaisadas.
- No se debe prometer que cambiar el tamaño de letra funcione como en EPUB.

La solución de paginación EPUB requiere investigación y pruebas de concepto en el Sprint 1. No se debe afirmar que siempre se podrán recuperar las páginas originales del libro cuando el archivo no incluya esa información.

### 3.2 Navegación y rendimiento

El lector no debe cargar obligatoriamente un número fijo de páginas por adelantado. El comportamiento acordado es:
1. Cargar el contenido visible.
2. Preparar contenido cercano para que el desplazamiento resulte fluido.
3. Cargar bajo demanda cuando la persona salte a una zona distante.
4. Liberar recursos que ya no sean necesarios, respetando estado y posición de lectura.

La estrategia concreta de caché y memoria será una decisión técnica posterior.

### 3.3 Controles del MVP
- Ajustar tamaño de letra cuando el formato lo permita.
- Utilizar desplazamiento vertical u horizontal en PDF.
- Guardar y recuperar la posición de lectura.
- Utilizar frases destacadas, resaltados personalizados y marcadores.

La lectura en voz alta (TTS), las animaciones configurables de cambio de página y las notas vinculadas a fragmentos quedan fuera del MVP y se reservan para una versión posterior.

## 4. Selección de texto

Al seleccionar texto se contemplan estas acciones en el MVP:
- **Guardar frase:** conservar el fragmento asociado al libro y, cuando sea posible, a su ubicación.
- **Resaltar:** aplicar un color de resaltado configurable y con nombre.
- **Copiar:** copiar el texto al portapapeles.

**Añadir nota vinculada al fragmento** no forma parte del MVP. Se reserva para una versión posterior.

Las frases guardadas podrán editarse desde el espacio de información del libro. Debe conservarse, cuando el formato lo permita, la referencia al documento y a la posición de origen.

## 5. Marcadores y progreso

Se contemplan dos usos del marcador:
- Recordar dónde quedó la lectura.
- Señalar una página especial para regresar a ella.

La interfaz debe evitar confundir el marcador de posición actual con marcadores personales adicionales. Las frases, los resaltados y los marcadores se asocian al libro; cuando sea posible, conservan además la referencia al archivo y a la ubicación de origen. Si se elimina el archivo, estos elementos permanecen asociados al libro, aunque la ubicación original podría dejar de estar disponible.

### 5.1 Reglas aprobadas de progreso

- Las páginas lógicas estables son la referencia principal del progreso. En PDF se utiliza la paginación propia del documento. En EPUB se aprovechan referencias originales cuando existan; si no existen, se investigará una paginación virtual estable, independiente del tamaño de letra.
- Una página se contabiliza al llegar a su final y avanzar a la siguiente. Saltar a otra página no contabiliza automáticamente las páginas intermedias.
- Retroceder y volver a leer una página no incrementa las páginas únicas del mismo registro.
- La posición y el progreso se conservan automáticamente.
- La última página se contabiliza cuando la persona llega al final y confirma que terminó el libro. Sin confirmación, el libro no pasa a Leído.
- No se contabilizan sesiones ni tiempo efectivo de lectura en el MVP.

### 5.2 Inicio del registro

Al completar cinco páginas leídas, se pregunta si se desea iniciar el registro. Si se acepta, esas cinco páginas se incorporan al progreso. Si se rechaza, la aplicación conserva temporalmente el recorrido y vuelve a preguntar después de diez páginas adicionales desde la última pregunta. También se permite iniciar el registro manualmente. La conservación temporal del recorrido previo a la confirmación deberá resolverse en el diseño técnico.

### 5.3 Pausa, abandono y relectura

Pausar o abandonar no elimina el progreso ni el historial. Al regresar a un libro abandonado, se puede continuar el registro anterior o iniciar una relectura independiente. Cada relectura mantiene su propio progreso y no duplica el libro en el conteo de obras únicas.

## 6. OCR y documentos escaneados

El reconocimiento óptico de caracteres (OCR) no forma parte del MVP. Una página que sea solo una imagen no garantiza selección de texto.

## 7. Relación con estadísticas

Pasar páginas no debe considerarse por sí solo evidencia de lectura. La regla para iniciar el registro se especifica en [Estadísticas e historial](reading-statistics.md).

## 8. Fuera del MVP o pendiente

- OCR integrado para PDF escaneados: fuera del MVP.
- Notas vinculadas a fragmentos: versión posterior.
- Lectura en voz alta (TTS): versión posterior.
- Animaciones configurables de cambio de página: versión posterior.
- Organización final de estanterías y listas: pendiente.
- Compatibilidad detallada con variantes de PDF y EPUB: pendiente de pruebas técnicas.
- Paginación EPUB estable/original: requiere investigación y prueba técnica.
- Sincronización entre dispositivos: no definida y no asumida.
