# Agenda Docente

Aplicación web progresiva para organizar cursos, clases y el seguimiento académico cotidiano en un dispositivo personal.

## Incluido en esta versión

- Cursos y alumnos, fichas individuales, historial y papelera.
- Asistencia y participación por clase, con borradores recuperables.
- Registro pedagógico de contenidos, objetivos, actividades, recursos, tareas y observaciones.
- Trabajos y actividades asignables a todo el curso o a alumnos seleccionados.
- Seguimiento de entregas, calificación y devolución descriptiva por alumno.
- Evaluaciones por fecha, modalidad, contenidos y período académico, con calificaciones numéricas o cualitativas, devoluciones y recuperatorios vinculados.
- Calificaciones intermedias alfabéticas por trimestre o cuatrimestre, configurables por curso.
- Planilla digital de notas separada por curso. Sus celdas se sincronizan con las fichas, los trabajos, las evaluaciones y las calificaciones intermedias, sin duplicar los datos.
- Informe imprimible por curso para compartir contenidos trabajados y desempeño registrado con un docente suplente.
- Respaldo e importación JSON, exportación CSV y almacenamiento local.
- Manifest, iconos y Service Worker para instalación y uso offline desde un origen seguro.
- Fondo visual azul y diseño adaptable a teléfono, tablet y computadora.

## Uso y datos

La app está pensada para uso personal y guarda los datos académicos en LocalStorage del dispositivo. Las planillas e informes se generan localmente; el docente decide si los imprime o comparte. Los datos de alumnos, cursos y calificaciones no deben subirse a GitHub. El repositorio contiene solo código fuente y recursos gráficos.

Para instalarla como PWA y activar el modo offline, publicá la carpeta mediante HTTPS o servila desde `localhost`. Los navegadores no permiten Service Workers al abrir `index.html` con `file://`.

## Próximas etapas

Quedan para etapas posteriores los nomencladores avanzados, exportación DOCX/PDF, Google Docs y generación asistida de informes.