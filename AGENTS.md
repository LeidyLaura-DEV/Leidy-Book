# Instrucciones para agentes de IA — Leidy-Book

## 1. Contexto del proyecto

Leidy-Book es una aplicación móvil Android, gratuita y de uso personal que reunirá cuatro áreas:

1. **Lectura:** libros PDF y EPUB, biblioteca, lectura en voz alta cuando el dispositivo lo permita y selección de texto.
2. **Estadísticas:** seguimiento del progreso, fichas literarias, hábitos y relecturas.
3. **Escritura:** notas personales y proyectos de escritura.
4. **Publicaciones:** preparación de contenido literario para compartir.

Las referencias de producto son UB Reader, Lite Writer y Wattpad. Se utilizan para analizar ideas y experiencias, no para copiar su contenido, diseño, marca o implementación.

## 2. Fase y alcance vigentes

El proyecto se encuentra en fase de **definición y documentación**.

La prioridad actual es producir documentación clara, coherente y útil para tomar decisiones sobre el producto.

**No implementes la aplicación ni generes código de producción, estructuras de proyecto, dependencias o configuraciones técnicas por iniciativa propia.** Solo cambia este alcance cuando la persona responsable lo solicite expresamente.

## 3. Fuentes de verdad

Consulta estos documentos antes de modificar el alcance:

- [README.md](README.md): resumen y punto de entrada.
- [Índice de documentación](docs/README.md): mapa de documentos.
- [Visión y alcance](docs/product/vision-and-scope.md): propósito y límites.
- [Requisitos funcionales](docs/requirements/functional-requirements.md): capacidades acordadas.
- [Requisitos no funcionales](docs/requirements/non-functional-requirements.md): cualidades y restricciones.
- [Decisiones pendientes](docs/open-decisions.md): cuestiones sin resolver.

Si hay una contradicción, no elijas arbitrariamente un documento. Señala el conflicto y solicita una decisión a la persona responsable.

## 4. Reglas obligatorias de trabajo

- Lee el `README.md` y los documentos relacionados antes de proponer cambios.
- Trata las decisiones explícitas de la persona responsable como fuente de verdad.
- No inventes funcionalidades, reglas de negocio, requisitos, tecnologías ni decisiones que no hayan sido aprobadas.
- Distingue claramente entre:
  - **Aprobado:** decisión confirmada.
  - **Propuesto:** alternativa que todavía necesita aprobación.
  - **Pendiente:** cuestión sin resolver.
  - **Descartado:** alternativa que ya se decidió no utilizar.
- Cuando falte información, registra la pregunta o presenta opciones con sus ventajas y desventajas. No conviertas una suposición en un requisito.
- Mantén la documentación en español, con lenguaje claro, preciso y consistente.
- Evita duplicar información. Cuando una decisión cambie, actualiza el documento responsable y revisa las referencias relacionadas.
- No elimines información válida ni reemplaces documentos completos sin necesidad.
- No añadas herramientas, servicios externos, integraciones ni dependencias sin una razón documentada y autorización cuando corresponda.
- No incluyas credenciales, tokens, contraseñas, datos personales ni secretos en el repositorio.
- No selecciones un lenguaje, framework, base de datos o arquitectura antes de que la persona responsable lo autorice tras evaluar alternativas.

## 5. Estructura documental actual

La documentación del producto está organizada de la siguiente manera:

- `docs/product/`: visión y alcance.
- `docs/requirements/`: requisitos funcionales y no funcionales.
- `docs/features/`: especificaciones de lectura, estadísticas, escritura y publicaciones.
- `docs/ux/`: navegación y lenguaje visual.
- `docs/architecture/`: conceptos del dominio y relaciones de datos; no implica una arquitectura técnica seleccionada.
- `docs/roadmap.md`: etapas y prioridades del producto.
- `docs/open-decisions.md`: decisiones pendientes.
- `docs/README.md`: índice de documentación.

Amplía esta estructura solo cuando exista una necesidad documental concreta. No crees carpetas vacías ni documentos duplicados.

## 6. Criterios para elaborar documentación

Cada documento debe:

- Tener un título y un propósito identificables.
- Explicar su alcance y, cuando corresponda, aquello que queda fuera de él.
- Utilizar términos consistentes con el resto del proyecto.
- Separar requisitos confirmados de ideas en evaluación.
- Incluir ejemplos solo cuando ayuden a eliminar ambigüedades.
- Registrar dependencias o decisiones relacionadas cuando sean relevantes.
- Evitar comprometer al proyecto con una solución técnica antes de que haya sido evaluada.

Para requisitos funcionales, procura describir el objetivo, las condiciones previas, el comportamiento esperado y los criterios de aceptación cuando esa información esté disponible.

Para decisiones importantes, documenta el contexto, las alternativas consideradas, la decisión tomada y sus consecuencias.

## 7. Forma de trabajar ante cada tarea

1. Identifica qué documento o aspecto del producto está afectado.
2. Comprueba qué información ya está definida.
3. Señala contradicciones o datos faltantes que puedan cambiar el resultado.
4. Realiza el cambio mínimo que resuelva la tarea.
5. Revisa coherencia, ortografía, enlaces y referencias cruzadas.
6. Resume qué cambió y qué cuestiones continúan pendientes.

Si una instrucción nueva contradice una decisión documentada, no resuelvas el conflicto silenciosamente: explica la contradicción y refleja el cambio solo cuando la persona responsable lo haya confirmado.

## 8. Calidad y límites

- Prioriza exactitud y trazabilidad por encima de cantidad de documentos.
- No afirmes que una función existe porque aparezca en una idea, referencia o propuesta.
- No presentes comparaciones con otras aplicaciones como hechos sin respaldo.
- No declares que el proyecto está listo para desarrollo mientras falten decisiones esenciales.
- No realices acciones destructivas, cambios de permisos o modificaciones de configuración del repositorio sin autorización explícita.

## 9. Criterio de finalización

Una tarea documental se considera terminada cuando el contenido solicitado está incorporado, es coherente con el alcance aprobado, no introduce decisiones no autorizadas y se ha informado con claridad de los cambios realizados y de los puntos que siguen abiertos.
