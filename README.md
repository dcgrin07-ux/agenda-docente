# Agenda Docente

Aplicación web progresiva para organizar cursos, clases y el seguimiento académico cotidiano.

## Incluido en esta versión

- Administración local de cursos y alumnos, fichas individuales, historial y papelera.
- Asistencia y participación por clase, con borradores recuperables.
- Registro pedagógico de contenidos, objetivos, actividades, recursos, tareas y observaciones.
- Trabajos prácticos y actividades con asignación a todo el curso o a alumnos seleccionados.
- Seguimiento de entregas, calificación y devolución descriptiva por alumno.
- Calificaciones intermedias alfabéticas por trimestre o cuatrimestre, configurables por curso.
- Respaldo e importación JSON, exportación CSV y almacenamiento local.
- Manifest, iconos y Service Worker para instalación y uso offline desde un origen seguro.
- Fondo visual azul y diseño adaptable a teléfono, tablet y computadora.

## Uso y datos

La aplicación guarda los datos académicos en LocalStorage del dispositivo. Los datos de alumnos, cursos y calificaciones no deben subirse a GitHub. El repositorio contiene solo código y recursos gráficos.

Para instalarla como PWA y activar el modo offline, publicá la carpeta mediante HTTPS o servila desde `localhost`. Los navegadores no permiten Service Workers al abrir `index.html` con `file://`.

## Próximas etapas

Quedan para etapas posteriores el módulo de evaluaciones y recuperatorios, períodos configurables con informes, nomencladores avanzados, documentos Word/PDF/Google Docs, generación asistida de informes y acceso multiusuario/suplentes.