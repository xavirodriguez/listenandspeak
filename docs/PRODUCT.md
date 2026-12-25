# Product Contract — Professional Language Shadowing

- **Estado:** Draft — consolidado a partir del concepto de producto y la auditoría de tres proyectos previos.
- **Versión:** 0.2
- **Última actualización:** 2026-12-25
- **Repositorio objetivo:** nuevo repositorio independiente (por crear).
- **Documentos relacionados:** `REQUIREMENTS.md`, `DECISIONS.md`, `PLAN.md`.

## 1. Visión

Una plataforma de práctica oral de idiomas para situaciones profesionales. Ayuda a las personas a convertir la práctica de speaking en un hábito frecuente mediante ejercicios breves, contextualizados y guiados.

El producto acompaña al usuario desde la escucha hasta la repetición oral. Utiliza reconocimiento de voz para hacer visible el progreso, no para juzgar la pronunciación.

## 2. Problema y oportunidad

**Hipótesis de problema:** quienes aprenden un idioma pueden conocer vocabulario y gramática, pero necesitan más oportunidades para practicar cómo expresarse en situaciones reales de su profesión. Encontrar contenido adecuado y mantener una rutina de speaking puede requerir demasiado esfuerzo.

Esta hipótesis aún necesita validación con usuarios. Los proyectos anteriores demuestran que ya se han construido herramientas de práctica oral, transcripción y generación de audio; no demuestran por sí mismos que el problema esté validado en el mercado.

## 3. Usuarios y contexto

### Usuario principal

Persona adulta que aprende un idioma y quiere desenvolverse mejor en conversaciones propias de su trabajo.

Su contexto inicial se define mediante:

- **Idioma objetivo:** idioma que quiere practicar.
- **Profesión:** ámbito laboral al que quiere adaptar los ejercicios.
- **Nivel MCER:** nivel aproximado A1–C2.

### Usuario secundario

Editor o responsable de contenido que prepara, revisa y publica ejercicios, transcripciones, segmentos, palabras y glosarios. El trabajo editorial es necesario para abastecer el catálogo, pero no implica que debamos desarrollar un CMS propio en el MVP.

### Necesidades que debemos validar

- Encontrar ejercicios relevantes para la profesión y el nivel.
- Poder practicar speaking en sesiones cortas y repetibles.
- Comprender el contenido antes de hablar.
- Recibir feedback útil sin sentir que se está realizando un examen de pronunciación.
- Reconocer el progreso y retomar la práctica con facilidad.

## 4. Propuesta de valor

Practicar comunicación oral profesional con ejercicios cortos y estructurados, audio claro, lectura sincronizada, glosario contextual y feedback visual positivo sobre las palabras que el sistema logra reconocer.

## 5. Objetivos del producto

1. Facilitar que el usuario inicie una práctica oral frecuente.
2. Reducir el esfuerzo necesario para encontrar ejercicios adecuados a su idioma, profesión y nivel.
3. Guiar al usuario mediante una experiencia consistente de escuchar, comprender y hablar.
4. Mostrar progreso verificable sin asignar notas de pronunciación.
5. Crear una base de contenido estructurada que permita añadir idiomas, profesiones, niveles y situaciones sin rediseñar la experiencia.

## 6. Principios de producto

| Principio | Consecuencia para el producto |
|---|---|
| **Practice over assessment** | El reconocimiento de voz apoya la práctica; no califica pronunciación ni acento. |
| **Progress without pressure** | Las palabras no reconocidas permanecen neutrales y nunca bloquean el avance. |
| **Professional, not corporate** | Contextos laborales realistas con una interfaz moderna, legible y humana. |
| **Short sessions, repeatable habit** | Ejercicios objetivo de 40–60 segundos y una acción clara para empezar. |
| **Evidence over illusion** | El producto solo muestra palabras o métricas respaldadas por datos medidos. |
| **Content before complexity** | Priorizar un catálogo pequeño, consistente y de calidad antes de construir generación automática o un CMS complejo. |
| **User control** | El usuario puede pausar, repetir, avanzar o salir sin quedar atrapado por el reconocimiento. |

## 7. Alcance del MVP

### Incluido

- Onboarding para seleccionar idioma, profesión y nivel MCER.
- Inicio con acceso al ejercicio recomendado, ruta de aprendizaje y resumen básico de actividad.
- Catálogo filtrado por idioma, profesión y nivel; solo contenido publicado.
- Ejercicios objetivo de 40–60 segundos.
- Reproductor con tres fases: **Listening → Read & Understand → Speak / Shadowing**.
- Audio con reproducción, pausa, progreso y control de velocidad donde corresponda.
- Transcripción sincronizada y glosario contextual.
- Práctica de una frase o segmento cada vez.
- Captura de voz y reconocimiento para comparar el habla con el texto de referencia.
- Feedback positivo por palabra reconocida, siempre que el motor aporte evidencia suficiente.
- Acción manual **Continuar** disponible aunque no haya reconocimiento o no se alcance el umbral.
- Cierre de práctica y registro de progreso, duración y actividad.
- Estados comprensibles para permisos denegados, micrófono no disponible, errores y falta de contenido.
- Contenido semilla preparado y revisado antes de la publicación.

### No incluido en el MVP

- Corrección, puntuación o diagnóstico de pronunciación, fonética o acento.
- Conversación libre con un tutor generativo.
- Traducción simultánea o traducción de voz en directo.
- Transcripción general de archivos de audio o vídeo subidos por el usuario.
- Generador de audiolibros, cuentos o narraciones largas.
- Importación arbitraria de PDF, EPUB o documentos para convertirlos automáticamente en cursos.
- Cola diaria de artículos de Wikipedia o recomendación editorial basada en IA.
- Exportación de WAV, MP3, SRT o VTT desde la experiencia del alumno.
- Integración con Google Drive u otros servicios externos de almacenamiento.
- Rankings, competición, puntos, medallas o recompensas infantiles.
- Un CMS propio completo. La selección de la herramienta editorial y el pipeline de publicación se resolverán por separado.
- Funcionalidades de formación en System Design presentes en uno de los proyectos previos; no pertenecen a este producto.

### Candidatos posteriores al MVP

- Herramientas internas para importar, limpiar, segmentar y revisar contenido.
- Asistencia de IA para proponer ejercicios, definiciones de glosario o metadatos, siempre con revisión humana.
- Generación y regeneración de TTS por lotes, selección de voces y estilos.
- Cola de recomendaciones o práctica diaria personalizada.
- Descarga de contenido y práctica offline más completa.
- Informes de progreso más detallados.
- Más motores TTS/ASR y más idiomas, una vez validada su calidad.

## 8. Experiencia principal

1. El usuario elige idioma, profesión y nivel MCER.
2. La aplicación presenta ejercicios publicados que coinciden con ese contexto.
3. El usuario inicia una práctica y escucha el audio.
4. Lee el texto sincronizado y consulta palabras del glosario.
5. Practica en voz alta una frase cada vez.
6. El sistema reconoce palabras con un matching tolerante y las destaca solo cuando la evidencia es suficiente.
7. El usuario decide cuándo continuar; el sistema no le obliga a repetir ni le penaliza.
8. La aplicación registra el progreso real y muestra un resumen al terminar.

## 9. Papel de la IA

La IA no constituye una funcionalidad única. El producto puede utilizar distintas capacidades con responsabilidades separadas:

| Capacidad | Papel | Situación en el MVP |
|---|---|---|
| **ASR / reconocimiento de voz** | Comparar el habla del usuario con el texto del ejercicio y apoyar el feedback. | Necesario; motor y latencia pendientes de validación. |
| **TTS / síntesis de voz** | Producir el audio de referencia de los ejercicios. | Necesario como capacidad, pero el audio puede estar preproducido; proveedor pendiente. |
| **IA generativa para contenido** | Ayudar a redactar ejercicios, ejemplos o glosarios. | No necesaria para el flujo del alumno; candidata para herramientas editoriales posteriores. |
| **Scoring/recomendación de contenido** | Ordenar o recomendar ejercicios. | No necesario para el MVP; no confundirlo con evaluación del alumno. |

El ASR no debe convertirse en un sistema de evaluación de pronunciación. La generación de contenido debe mantener revisión editorial y trazabilidad de fuentes.

## 10. Indicadores de éxito

No hay objetivos numéricos aprobados todavía. Primero debemos validar la instrumentación y la definición de cada evento.

| Métrica candidata | Definición que debemos cerrar |
|---|---|
| Activación | Porcentaje de usuarios que completan onboarding e inician su primera práctica dentro de un periodo definido. |
| Frecuencia de práctica | Días distintos en los que un usuario completa al menos una práctica. |
| Finalización | Ejercicios completados / ejercicios iniciados, distinguiendo avance manual de reconocimiento. |
| Volumen de práctica | Tiempo de práctica y ejercicios completados por usuario y periodo. |
| Retención | Usuarios que vuelven a practicar en una semana posterior a su primera práctica. |
| Calidad del reconocimiento | Precisión de palabras detectadas, falsos positivos, falsos negativos y latencia, medidos con un conjunto de pruebas. |
| Fiabilidad | Porcentaje de sesiones en las que audio, micrófono y flujo de práctica completan sin error bloqueante. |

No se debe utilizar el porcentaje de palabras reconocidas como una nota de pronunciación ni como única medida de aprendizaje.

## 11. Hipótesis y riesgos principales

- Las prácticas de 40–60 segundos pueden reducir la barrera de entrada y favorecer la constancia.
- La adaptación a profesión y MCER puede aumentar la relevancia percibida del contenido.
- El reconocimiento de voz palabra a palabra puede mejorar la sensación de feedback, pero su latencia y fiabilidad deben demostrarse en dispositivos reales.
- Los navegadores y sistemas operativos pueden ofrecer capacidades distintas para captura, reconocimiento y reproducción de audio.
- Los modelos locales pueden consumir memoria, CPU/GPU, batería y tiempo de descarga; los servicios remotos introducen latencia, costes y tratamiento de datos externos.
- La generación de audio necesita consistencia de pronunciación, voz, ritmo, segmentación y marcas temporales.
- Un catálogo profesional útil requiere contenido bien escrito, clasificado y revisado; generar mucho contenido no garantiza calidad.
- El código previo está centrado en francés y en casos de uso diferentes. Su reutilización exige generalización lingüística, pruebas y revisión de dependencias.

## 12. Criterio general de éxito del MVP

Un usuario puede configurar su contexto, encontrar un ejercicio relevante, completar el flujo de escucha–lectura–shadowing, recibir feedback honesto y no punitivo y consultar el progreso registrado. El producto debe seguir siendo utilizable si el reconocimiento de voz no está disponible, aunque en ese caso el feedback automático quede limitado.

## 13. Descubrimiento pendiente

- ¿Qué combinación de idioma y profesión debe inaugurar el catálogo?
- ¿Quién es el primer segmento de usuario que más necesita este producto?
- ¿Qué situaciones profesionales deben cubrir los primeros ejercicios?
- ¿Qué dispositivos y navegadores serán obligatorios para el MVP?
- ¿Qué latencia de feedback se considera suficientemente inmediata?
- ¿Qué nivel de falsos positivos y falsos negativos resulta aceptable?
- ¿Cómo se medirá la finalización cuando el usuario avanza manualmente?
- ¿Qué política se aplicará a audio, transcripciones y datos de voz?
- ¿El producto necesitará cuenta y sincronización entre dispositivos en el MVP?
