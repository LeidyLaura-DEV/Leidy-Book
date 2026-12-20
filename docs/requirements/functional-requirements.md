# Requisitos funcionales

Este documento consolida las capacidades funcionales conocidas. Los detalles específicos se desarrollan en los documentos de cada área.

## 1. Estados

- **Aprobado:** comportamiento acordado.
- **Parcial:** capacidad acordada, pero faltan reglas o detalles.
- **Pendiente:** no debe considerarse cerrado hasta decidirlo.
- **Fuera de alcance:** no se contempla en la primera etapa.

## 2. Biblioteca y lectura

| ID | Requisito | Estado |
|---|---|---|
| RF-LEC-01 | Importar archivos locales PDF y EPUB. | Aprobado |
| RF-LEC-02 | Mostrar una biblioteca de libros importados. | Aprobado |
| RF-LEC-03 | Buscar por título o autor. | Aprobado |
| RF-LEC-04 | Ordenar por título, autor o fecha de incorporación, ascendente o descendente. | Aprobado |
| RF-LEC-05 | Conservar metadatos como título, autor y género, sin exigir ISBN, editorial ni año. | Aprobado |
| RF-LEC-06 | Seleccionar texto y guardar frases, resaltar, añadir notas o copiar. | Aprobado |
| RF-LEC-07 | Configurar colores de resaltado y asignarles nombres. | Aprobado |
| RF-LEC-08 | Crear marcadores para recordar el punto de lectura o señalar una página especial. | Aprobado |
| RF-LEC-09 | Usar lectura en voz alta cuando sea compatible con el dispositivo. | Aprobado, sujeto a capacidades del dispositivo |
| RF-LEC-10 | Ajustar tamaño de letra en formatos que lo permitan, principalmente EPUB. | Aprobado |
| RF-LEC-11 | Elegir animación de paso de página. | Aprobado |
| RF-LEC-12 | Navegar por PDF con desplazamiento vertical u horizontal. | Aprobado |
| RF-LEC-13 | Cargar contenido visible, preparar contenido cercano y atender saltos distantes bajo demanda. | Aprobado como criterio |
| RF-LEC-14 | Aplicar OCR a PDF escaneados. | Fuera de alcance actual |

Detalles: [Lectura y biblioteca](../features/reading-and-library.md).

## 3. Estadísticas y diario

| ID | Requisito | Estado |
|---|---|---|
| RF-EST-01 | Asociar una ficha a un libro aunque no exista un archivo digital local. | Aprobado |
| RF-EST-02 | Registrar libros leídos con anterioridad o en papel, Wattpad u otra plataforma. | Aprobado |
| RF-EST-03 | Indicar procedencia: físico, Wattpad, PDF, EPUB u otra plataforma. | Aprobado |
| RF-EST-04 | Usar estados Pendiente, Leyendo, En pausa, Abandonado y Leído. | Aprobado |
| RF-EST-05 | Al alcanzar cinco páginas leídas, preguntar si se desea iniciar el registro; iniciarlo solo tras confirmación. | Aprobado |
| RF-EST-06 | Al llegar al final, preguntar si se terminó; requerir confirmación para marcar Leído. | Aprobado |
| RF-EST-07 | Incluir en la ficha título, autor, fechas, calificación de 1 a 10, género predominante, frases y sinopsis. | Aprobado |
| RF-EST-08 | Permitir editar frases guardadas y sinopsis. | Aprobado |
| RF-EST-09 | Registrar fechas históricas exactas o aproximadas. | Aprobado |
| RF-EST-10 | Registrar relecturas sin duplicar el total de libros únicos terminados. | Aprobado |
| RF-EST-11 | Mostrar estadísticas mensuales y anuales, rachas, preferencias, géneros y autores. | Aprobado; fórmulas pendientes |
| RF-EST-12 | Exportar fichas literarias como imágenes a la galería. | Aprobado |
| RF-EST-13 | Compartir estadísticas como imágenes. | Aprobado; formatos y plantillas pendientes |

Detalles: [Estadísticas y diario](../features/reading-statistics.md).

## 4. Escritura

| ID | Requisito | Estado |
|---|---|---|
| RF-ESC-01 | Ofrecer un espacio de notas personales. | Aprobado |
| RF-ESC-02 | Organizar notas mediante carpetas o temas. | Aprobado |
| RF-ESC-03 | Ofrecer una modalidad de proyectos de escritura. | Aprobado |
| RF-ESC-04 | Organizar proyectos como novelas mediante borradores y capítulos. | Aprobado |
| RF-ESC-05 | Guardar automáticamente para reducir pérdidas ante cierres inesperados. | Aprobado |
| RF-ESC-06 | Incluir historial avanzado de versiones. | Pospuesto / no prioritario |

Detalles: [Espacio de escritura](../features/writing.md).

## 5. Preparación de publicaciones

| ID | Requisito | Estado |
|---|---|---|
| RF-PUB-01 | Preparar contenido destinado a Instagram y Facebook. | Aprobado |
| RF-PUB-02 | Contemplar reseñas, citas, reflexiones y carruseles. | Aprobado |
| RF-PUB-03 | Guardar borradores y organizarlos por tema. | Aprobado |
| RF-PUB-04 | Aplicar diseños y exportar resultados. | Aprobado en principio; formatos por especificar |
| RF-PUB-05 | Publicar automáticamente en redes sociales. | Fuera de alcance de la primera etapa |

Detalles: [Taller de publicaciones](../features/publication-workspace.md).

## 6. Datos, privacidad y organización

| ID | Requisito | Estado |
|---|---|---|
| RF-DAT-01 | Almacenar localmente los datos principales. | Aprobado |
| RF-DAT-02 | Disponer de un mecanismo de copia de seguridad. | Aprobado; mecanismo pendiente |
| RF-DAT-03 | Disponer de una papelera dentro de la aplicación. | Aprobado |
| RF-DAT-04 | Eliminar definitivamente tras 30 días los elementos en papelera que no se hayan recuperado. | Aprobado |
| RF-DAT-05 | Distinguir entre eliminar un archivo digital y eliminar una ficha. | Aprobado |
| RF-DAT-06 | Si se elimina solo el archivo, conservar la ficha y sus datos asociados. | Aprobado |
| RF-DAT-07 | Definir qué ocurre con los datos relacionados al eliminar una ficha. | Pendiente |

## 7. Navegación y preferencias

- Menú lateral desplegable desde la izquierda. **Aprobado.**
- Barra de búsqueda en la zona superior derecha. **Aprobado.**
- Tema claro y tema oscuro. **Aprobado.**
- Idioma inicial español. **Aprobado.**
- Organización exacta de estanterías, filtros y listas predefinidas. **Pendiente.**

## 8. Criterios generales de aceptación

La presencia de una funcionalidad en esta lista no significa que esté completamente especificada. Antes de cerrar su diseño deben definirse, según corresponda, sus flujos, estados alternativos, validaciones, errores, persistencia, comportamiento offline y criterios verificables.
