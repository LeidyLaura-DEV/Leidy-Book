# Requisitos no funcionales

## 1. Propósito

Se describen las cualidades y restricciones que deben guiar el diseño del producto, sin seleccionar prematuramente una tecnología. Los valores medibles y las pruebas concretas se definirán durante la especificación técnica.

## 2. Plataforma y distribución

- **RNF-01 — Plataforma:** primera versión para Android.
- **RNF-02 — Coste:** aplicación gratuita.
- **RNF-03 — Idioma:** interfaz inicial en español.
- **RNF-04 — Uso:** aplicación personal, sin multiusuario.

## 3. Disponibilidad sin conexión

- **RNF-05 — Offline-first:** las funciones centrales deben estar disponibles sin conexión a Internet.
- **RNF-06 — Datos locales:** la información principal se guardará en el dispositivo.
- **RNF-07 — Dependencias:** la conexión externa no debe ser necesaria para abrir la biblioteca, consultar fichas, leer archivos locales o editar notas y proyectos.
- **RNF-08 — Voz:** la lectura en voz alta dependerá del motor TTS y de las voces disponibles en Android. No se garantiza que toda voz funcione sin conexión.

## 4. Rendimiento y consumo

- **RNF-09 — Respuesta:** las operaciones habituales de navegación y consulta deben sentirse rápidas.
- **RNF-10 — Memoria:** el lector debe evitar cargar innecesariamente documentos completos de gran tamaño.
- **RNF-11 — Carga progresiva:** priorizar contenido visible y preparar contenido cercano. Los saltos distantes cargarán lo necesario bajo demanda.
- **RNF-12 — Almacenamiento:** evitar duplicaciones y crecimiento innecesario del espacio ocupado.
- **RNF-13 — Resiliencia:** gestionar cierres inesperados sin perder el trabajo ya guardado.

No se han fijado umbrales en milisegundos, memoria máxima ni tamaño de instalación. Deben establecerse tras decidir dispositivos objetivo y tecnologías.

## 5. Persistencia y recuperación

- **RNF-14 — Guardado automático:** el contenido escrito debe guardarse automáticamente.
- **RNF-15 — Recuperación:** reducir pérdidas ante interrupciones, cierres forzados o falta de energía.
- **RNF-16 — Copias de seguridad:** ofrecer copias manuales y automáticas, guardadas localmente, con frecuencia automática configurable y protección reforzada. Las copias incluyen datos de la aplicación y excluyen los archivos PDF/EPUB importados.
- **RNF-17 — Papelera:** los libros, fichas y archivos enviados a la papelera única serán recuperables durante 30 días naturales desde su eliminación; también se permite el vaciado manual.
- **RNF-18 — Integridad:** mantener coherentes las relaciones entre libros, fichas, archivos, registros, frases, marcadores y estadísticas al eliminar o restaurar información. Los conflictos deben revisarse antes de completar la restauración; no se reemplaza información automáticamente.
- **RNF-18A — Historial de elementos eliminados:** los elementos en papelera continúan incluidos en estadísticas e historial, diferenciados de los elementos activos.

## 6. Privacidad y seguridad

- **RNF-19 — Privacidad local:** no habrá cuentas de usuario ni colaboración multiusuario en el alcance inicial.
- **RNF-20 — Protección:** los datos locales y las copias de seguridad deben protegerse frente a accesos o pérdidas no deseadas.
- **RNF-21 — Transparencia:** explicar qué información se guarda y qué contiene una copia de seguridad.
- **RNF-22 — Permisos mínimos:** la implementación solicitará solo permisos necesarios para importar, leer, exportar o respaldar información.

El mecanismo técnico de protección reforzada, el cifrado y la gestión de claves siguen pendientes de decisión técnica. La posibilidad de exportar las copias a otra ubicación también queda pendiente de evaluación. El almacenamiento local no protege frente a pérdida, robo o avería del dispositivo.

## 7. Experiencia y accesibilidad

- **RNF-23 — Temas:** ofrecer tema claro y oscuro.
- **RNF-24 — Lectura configurable:** los controles visuales facilitarán la lectura.
- **RNF-25 — Consistencia:** las cuatro áreas compartirán patrones de navegación y lenguaje visual.
- **RNF-26 — Simplicidad:** la metáfora lunar será un recurso visual y de organización, no una temática astrológica que dificulte la comprensión.

## 8. Mantenibilidad

- **RNF-27 — Evolución:** las áreas podrán ampliarse sin romper relaciones y reglas establecidas.
- **RNF-28 — Trazabilidad:** las decisiones se documentarán y distinguirán de las propuestas.
- **RNF-29 — Independencia tecnológica:** no se fijará lenguaje, framework, base de datos ni arquitectura antes de evaluar requisitos, capacidades y mantenimiento.

## 9. Verificación futura

Se definirán pruebas para funcionamiento sin conexión, recuperación de datos, importación de archivos grandes, consumo de memoria, lectura prolongada, exportación, restauración de copias y comportamiento ante interrupciones.

Los criterios cuantitativos se añadirán cuando exista una base técnica y un conjunto de dispositivos de referencia.
