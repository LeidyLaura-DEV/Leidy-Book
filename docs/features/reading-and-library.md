# Lectura y biblioteca

## 1. Objetivo

La biblioteca y el lector son el núcleo de la primera etapa. Deben permitir incorporar libros desde el dispositivo, encontrarlos fácilmente y leerlos con controles adecuados al formato.

## 2. Biblioteca

### 2.1 Importación
- Formatos iniciales: PDF y EPUB.
- Los libros se importan desde archivos disponibles en el dispositivo.
- Una ficha de libro puede existir aunque el archivo no esté importado o deje de estar disponible.

### 2.2 Información
La ficha puede conservar título, autor, género y otros metadatos útiles. No se exigirán ISBN, editorial ni año en el alcance acordado.

La información bibliográfica y la referencia al archivo digital son conceptos distintos. Véase [Conceptos y relaciones de datos](../architecture/product-data-concepts.md).

### 2.3 Búsqueda y ordenación
- Buscar por título o autor.
- Ordenar por título, autor o fecha de incorporación.
- Permitir orden ascendente y descendente.

### 2.4 Estanterías y listas
Está aprobada la existencia de una biblioteca. La organización definitiva en estanterías, filtros automáticos y listas personalizadas sigue pendiente.

Como propuesta se ha considerado una biblioteca general con filtros por estado y listas personales. No debe tratarse como diseño aprobado hasta confirmación.

## 3. Experiencia del lector

### 3.1 Diferencias entre formatos

**EPUB**
- El texto puede redistribuirse según tamaño de letra y preferencias visuales.
- El ajuste de tamaño de letra tiene especial relevancia.

**PDF**
- Conserva una disposición fija de página.
- Debe permitir desplazamiento vertical u horizontal, útil también para documentos con viñetas o páginas apaisadas.
- No se debe prometer que cambiar el tamaño de letra funcione como en EPUB.

### 3.2 Navegación y rendimiento

El lector no debe cargar obligatoriamente un número fijo de páginas por adelantado. El comportamiento acordado es:
1. Cargar el contenido visible.
2. Preparar contenido cercano para que el desplazamiento resulte fluido.
3. Cargar bajo demanda cuando la persona salte a una zona distante.
4. Liberar recursos que ya no sean necesarios, respetando estado y posición de lectura.

La estrategia concreta de caché y memoria será una decisión técnica posterior.

### 3.3 Controles
- Ajustar tamaño de letra cuando el formato lo permita.
- Elegir una animación de paso de página.
- Utilizar desplazamiento vertical u horizontal en PDF.
- Activar lectura en voz alta cuando el dispositivo lo permita.

La disponibilidad de voces y su funcionamiento offline dependen del motor TTS de Android y de las voces instaladas. No se garantiza una voz offline universal.

## 4. Selección de texto

Al seleccionar texto se contempla un menú contextual con estas acciones:
- **Guardar frase:** conservar el fragmento asociado al libro y a su ubicación.
- **Resaltar:** aplicar un color de resaltado.
- **Añadir nota:** vincular una anotación al fragmento.
- **Copiar:** copiar el texto al portapapeles.

Los colores de resaltado serán configurables y podrán tener nombres definidos por la persona. Las frases guardadas podrán editarse desde la ficha literaria. Debe conservarse, cuando el formato lo permita, la referencia al documento y a la posición de origen.

## 5. Marcadores y progreso

Se contemplan dos usos del marcador:
- Recordar dónde quedó la lectura.
- Señalar una página especial para regresar a ella.

La interfaz debe evitar confundir el marcador de posición actual con marcadores personales adicionales.

## 6. OCR y documentos escaneados

El reconocimiento óptico de caracteres (OCR) no forma parte de la primera versión. Una página que sea solo una imagen no garantiza selección de texto.

Cuando el archivo permita seleccionar texto, se podrá utilizar el menú contextual. En otro caso, la persona podrá escribir manualmente una nota o transcripción propia. La incorporación futura de OCR requerirá una decisión de alcance y evaluación de coste.

## 7. Relación con estadísticas

Pasar páginas no debe considerarse por sí solo evidencia de lectura. La regla para iniciar el registro se especifica en [Estadísticas y diario](reading-statistics.md).

## 8. Fuera de alcance o pendiente

- OCR integrado: fuera de alcance de la primera versión.
- Organización final de estanterías y listas: pendiente.
- Compatibilidad detallada con variantes de PDF y EPUB: pendiente de pruebas técnicas.
- Gestor de voces TTS y controles avanzados: pendiente.
- Sincronización entre dispositivos: no definida y no asumida.
