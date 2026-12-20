# Estadísticas y diario de lectura

## 1. Objetivo

Este módulo registra la relación de la persona con los libros, el progreso de lectura y su historial. Debe representar tanto libros gestionados desde la aplicación como lecturas anteriores o realizadas en otros soportes.

## 2. Ficha independiente del archivo

Una ficha representa el libro como obra dentro de la biblioteca personal. Puede existir aunque el archivo PDF o EPUB no esté en el dispositivo.

La procedencia podrá indicar libro físico, Wattpad, PDF, EPUB u otra plataforma. No debe confundirse procedencia con formato de archivo: un libro físico no tiene un archivo digital local asociado, mientras que un archivo PDF puede eliminarse y conservarse la ficha.

## 3. Estados de lectura

| Estado | Significado |
|---|---|
| Pendiente | Se desea leer, pero la lectura no se ha iniciado. |
| Leyendo | Lectura iniciada y activa. |
| En pausa | Lectura detenida temporalmente, conservando progreso e historial. |
| Abandonado | Se decidió no continuar por el momento; se conservan los datos para una posible reanudación. |
| Leído | Lectura terminada tras confirmación de la persona. |

Pasar un libro a En pausa o Abandonado no debe borrar progreso ni fechas.

## 4. Inicio del registro

La regla acordada para evitar registros falsos por pasar páginas rápidamente es:

1. La persona abre un libro y comienza a leer.
2. Al alcanzar cinco páginas leídas, la aplicación pregunta si desea iniciar el registro.
3. El registro comienza solo después de la confirmación.

La aplicación no debe asumir que hojear páginas equivale a leerlas.

**Pendiente:** definir con precisión qué se considera una página leída en cada formato y cómo se comporta la regla con cambios de tamaño de letra en EPUB, saltos de página, reanudaciones y sesiones separadas.

## 5. Finalización

Al alcanzar el final del libro, la aplicación pregunta si la persona terminó. El estado Leído requiere confirmación explícita. Llegar al final técnico del archivo no debe cerrar la lectura automáticamente.

## 6. Fechas y registros históricos

Se podrá añadir un libro leído antes de utilizar la aplicación o leído en otra plataforma. No se exigirá que esté presente en el dispositivo.

Las fechas podrán ser exactas o aproximadas, por ejemplo, solo el año cuando no se recuerde el día. No se deben inventar días para completar una racha histórica. Las estadísticas deben distinguir registros exactos de aproximados cuando esa diferencia afecte el cálculo.

## 7. Ficha literaria

La ficha incluirá:
- Título y autor.
- Fecha de inicio y fecha de finalización, cuando existan.
- Calificación de 1 a 10.
- Género predominante y, si se desea, géneros secundarios.
- Frases destacadas guardadas durante la lectura, editables.
- Sinopsis existente o introducida/editada manualmente.
- Procedencia de la lectura.

En la imagen exportada de la ficha, el título del libro debe aparecer como dato fijo y no editable. El autor también debe mostrarse como información identificativa.

## 8. Relecturas y conteo de libros

Se utilizará el indicador **Relecturas** para registrar cuántas veces se ha vuelto a leer una obra.

Reglas acordadas:
- La primera lectura y las relecturas son eventos distintos asociados a la misma ficha.
- Se conservarán las fechas de relectura y la fecha de la última vez que se leyó.
- Las relecturas podrán aparecer como estadística independiente.
- Un mismo libro contará una sola vez en el total de libros únicos terminados, aunque se haya leído muchas veces.

Ejemplo: 20 libros únicos terminados y 7 relecturas deben seguir representando 20 libros únicos, no 27.

**Pendiente:** definir el tratamiento de relecturas incompletas, relecturas pausadas y separación de métricas por primera lectura y relectura.

## 9. Estadísticas

Se contemplan vistas mensuales y anuales, rachas y análisis de preferencias, géneros y autores. También se podrán consultar valoraciones y tendencias personales.

Las fichas literarias y las estadísticas podrán compartirse como imágenes. La exportación debe permitir guardar el resultado en la galería para compartirlo mediante otras aplicaciones.

No se han definido todas las fórmulas, límites de período, criterios de racha ni tratamiento de fechas aproximadas. No se debe mostrar precisión falsa cuando los datos históricos sean incompletos.

## 10. Papelera y eliminación

La papelera distinguirá:
- Eliminar un archivo digital y conservar la ficha.
- Eliminar la ficha del libro.

Cuando solo se elimine el archivo, las notas, frases, progreso, estadísticas e historial asociados a la ficha deben permanecer.

La eliminación de una ficha y el tratamiento de sus elementos relacionados siguen pendientes de una regla detallada. Los elementos enviados a papelera serán recuperables durante 30 días.

## 11. Exportación

Las fichas literarias y las estadísticas se podrán exportar como imágenes a la galería. Quedan pendientes los tamaños, las plantillas, los campos opcionales y los formatos de imagen.
