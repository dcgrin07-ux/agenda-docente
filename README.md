# Agenda Docente

Aplicación web progresiva para la organización docente y el seguimiento académico.

## Principios del proyecto

- Conservar la estética oscura, la paleta y los patrones de interacción del Cuaderno Docente Digital original.
- Mantener HTML, CSS y JavaScript sin dependencias innecesarias.
- Priorizar el uso móvil y tablet, con funcionamiento local sin conexión.
- Guardar los datos escolares en el dispositivo mediante LocalStorage. No subir datos de estudiantes al repositorio.
- Mantener importación y exportación de respaldos JSON y compatibilidad con respaldos anteriores.

## Módulos previstos

- Cursos y alumnos.
- Asistencia y participación por clase.
- Registro de clase: tema, contenidos, actividades, observaciones y enlaces a materiales.
- Trabajos prácticos y evaluaciones: entregas, pendientes, notas y recuperatorios.
- Seguimiento por períodos trimestrales o cuatrimestrales, configurable por curso.
- Nomencladores alfabéticos configurables por el docente, con conservación histórica de las categorías usadas.
- Calificaciones numéricas, informes intermedios y calificación final.
- Fichas individuales e informes integrales imprimibles/exportables.
- Papelera, respaldos JSON y exportación CSV.

## Seguridad y privacidad

Los datos de alumnos, cursos y calificaciones son locales al dispositivo. No deben incorporarse al repositorio ni a los commits. Este repositorio contiene únicamente el código fuente y recursos gráficos de la aplicación.

## Estado

Repositorio inicializado. La implementación se realizará de forma incremental, preservando las funciones existentes y verificando la compatibilidad con los respaldos previos.
