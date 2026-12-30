# Arquitectura — Educational AI Learning Platform

## Caso de uso y enfoque
El cuaderno original se diseñó para formación continua de adultos: lectura estructurada, síntesis de contenidos, ejercicios y navegación autónoma. Esta edición pública representa sus patrones funcionales con materiales nuevos de ejemplo.

## Stack y flujo
- HTML semántico, CSS responsive, JavaScript sin dependencias.
- Datos de ejemplo embebidos en un arreglo de módulos.
- Vista por unidad y pestañas Estudiar, Practicar y Ayuda de estudio.
- Evaluación formativa: una respuesta correcta completa una unidad; las respuestas incorrectas tienen retroalimentación y se pueden repetir.
- Progreso y preferencia de tamaño: localStorage. Si el almacenamiento no está disponible, la experiencia sigue operativa durante la sesión.
- Lectura: SpeechSynthesis del navegador; depende de dispositivo y configuración.
- Ayuda: búsqueda de términos en contenido local, sin inferencia generativa.

## Seguridad y privacidad
No hay backend, llamadas a servicios externos, credenciales, rastreadores, registros de alumnos ni material de cursos privados. No se afirma que las voces del sistema funcionen sin conexión en todos los dispositivos. El usuario puede borrar el progreso mediante la configuración de almacenamiento del navegador.

## Siguiente iteración
Carga de documentos con autorización y controles de acceso; recuperación con citas verificables; tutor generativo con límites; evaluación de exactitud, accesibilidad y privacidad; medición de resultados de aprendizaje. Todas estas capacidades son futuras y no están implementadas en la demo.
