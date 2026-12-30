# Educational AI Learning Platform

**Autora / Author:** Alejandra Arroyo Uribe  
**Contexto:** Proyecto aplicado de IA y diseño de experiencias educativas para formación continua.  
**Estado:** Demo pública autocontenida; versión original privada no incluida.

## Qué resuelve
Transforma materiales complejos en una experiencia de aprendizaje navegable, orientada al estudio autónomo, la comprensión progresiva y la práctica con retroalimentación.

El caso original fue un cuaderno interactivo de seis módulos de formación para una profesional de la educación. La versión pública demuestra el flujo con tres unidades originales de ejemplo; no incluye registros personales, materiales de terceros, audios ni evaluaciones oficiales.

## Demo funcional
Abre `index.html` en un navegador moderno, o clona el repositorio y ejecuta un servidor estático local:
```bash
python3 -m http.server 8000
```
Visita http://localhost:8000. No se necesita ninguna cuenta, instalación de dependencias ni clave API.

- Unidades de estudio y casos prácticos.
- Preguntas interactivas con retroalimentación inmediata.
- Progreso guardado localmente en el navegador.
- Lectura por voz mediante Web Speech API (según navegador y voces disponibles).
- Búsqueda local de conceptos; ajustes de tamaño de texto.
- Diseño adaptable a móvil y escritorio.

## IA y límites
El proyecto original se apoyó en IA para estructurar contenidos y crear recursos de estudio. La demo pública no llama a modelos de IA ni simula respuestas generativas: la ayuda usa el contenido local. No se publican resultados de impacto no medidos. Las funciones de tutor generativo, carga de documentos y RAG requieren una fase posterior con evaluación y gobernanza de datos.

## Documentación
- [Arquitectura y decisiones](docs/architecture.md)
- [Checklist operativo](CHECKLIST.md)
- [Historial](CHANGELOG.md)

## English summary
An applied educational AI project that turns complex learning resources into a self-paced interactive workbook. This public, privacy-preserving demo uses original sample learning materials, quizzes, progress tracking, text-to-speech and local concept search. It does not include live AI inference, personal data, or third-party course materials.

No open-source license is granted by this publication.
