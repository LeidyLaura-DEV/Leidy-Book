# Instrucciones para agentes de IA — Leidy-Book

## 1. Contexto del proyecto

Leidy-Book es una aplicación móvil que reunirá cuatro áreas:

1. **Lectura:** lectura de libros PDF y EPUB, organización mediante listas, lectura en voz alta del dispositivo y selección de texto.
2. **Estadísticas:** seguimiento del progreso y de los hábitos de lectura.
3. **Escritura:** creación y organización de textos propios.
4. **Publicaciones:** preparación de contenido para cuentas y espacios especializados en literatura.

Las referencias de producto son UB Reader, Lite Writer y Wattpad. Se utilizan para analizar ideas y experiencias, no para copiar su contenido, diseño, marca o implementación.

## 2. Fase y alcance vigentes

El proyecto se encuentra en una fase de **definición y documentación**.

La prioridad actual es producir documentación clara, coherente y útil para tomar decisiones sobre el producto.

**No implementes la aplicación ni generes código de producción, estructuras de proyecto, dependencias o configuraciones técnicas por iniciativa propia.** Solo cambia este alcance cuando la persona responsable lo solicite expresamente.

## 3. Reglas obligatorias de trabajo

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

## 4. Criterios para elaborar documentación

Cada documento debe:

- Tener un título y un propósito identificables.
- Explicar su alcance y, cuando corresponda, aquello que queda fuera de él.
- Utilizar términos consistentes con el resto del proyecto.
- Separar requisitos confirmados de ideas en evaluación.
- Incluir ejemplos solo cuando ayuden a eliminar ambigüedades.
- Registrar dependencias o decisiones relacionadas cuando sean relevantes.
- Evitar comprometer al proyecto con una solución técnica antes de que haya sido evaluada.

Para requisitos funcionales, procura describir el objetivo, el actor, las condiciones previas, el comportamiento esperado y los criterios de aceptación cuando esa información esté disponible.

Para decisiones importantes, documenta el contexto, las alternativas consideradas, la decisión tomada y sus consecuencias.

## 5. Organización futura

La estructura del repositorio podrá ampliarse conforme crezca la documentación. No crees carpetas vacías ni impongas una estructura extensa antes de que exista contenido que la justifique.

Una posible organización, todavía sujeta a aprobación, es:

- `docs/product/`: visión, alcance y perfiles de usuario.
- `docs/requirements/`: requisitos funcionales y no funcionales.
- `docs/ux/`: navegación, flujos y criterios de experiencia.
- `docs/decisions/`: decisiones y cuestiones técnicas cuando llegue el momento.
- `docs/features/`: especificaciones de las cuatro áreas funcionales.

Esta estructura es una propuesta, no una arquitectura aprobada.

## 6. Forma de trabajar ante cada tarea

1. Identifica qué documento o aspecto del producto está afectado.
2. Comprueba qué información ya está definida.
3. Señala contradicciones o datos faltantes que puedan cambiar el resultado.
4. Realiza el cambio mínimo que resuelva la tarea.
5. Revisa coherencia, ortografía, enlaces y referencias cruzadas.
6. Resume qué cambió y qué cuestiones continúan pendientes.

Si una instrucción nueva contradice una decisión documentada, no resuelvas el conflicto silenciosamente: explica la contradicción y refleja el cambio solo cuando la persona responsable lo haya confirmado.

## 7. Calidad y límites

- Prioriza exactitud y trazabilidad por encima de cantidad de documentos.
- No afirmes que una función existe porque aparezca en una idea, referencia o propuesta.
- No presentes comparaciones con otras aplicaciones como hechos sin respaldo.
- No declares que el proyecto está listo para desarrollo mientras falten decisiones esenciales.
- No realices acciones destructivas, cambios de permisos o modificaciones de configuración del repositorio sin autorización explícita.

## 8. Criterio de finalización

Una tarea documental se considera terminada cuando el contenido solicitado está incorporado, es coherente con el alcance aprobado, no introduce decisiones no autorizadas y se ha informado con claridad de los cambios realizados y de los puntos que siguen abiertos.
