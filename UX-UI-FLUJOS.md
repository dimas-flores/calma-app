# Flujos y pantallas UX/UI

## Personas y tareas

La aplicación móvil está dirigida a personas que desean registrar su bienestar y consultar recursos de apoyo. Sus tareas principales son acceder, completar un cuestionario, consultar resultados, registrar experiencias y seguir su progreso.

## Mapa de pantallas

| Flujo | Pantallas del repositorio | Qué revisar |
| --- | --- | --- |
| Acceso | `LoginScreen`, `RegisterScreen` | Errores comprensibles, recuperación y continuidad de la sesión. |
| Evaluación | `QuestionnaireScreen`, `ResultsScreen` | Preguntas claras, progreso visible y lectura de resultados. |
| Uso diario | `HomeScreen`, `JournalScreen`, `ProgressScreen`, `AdvancedStatsScreen` | Entrada rápida y comprensión de los indicadores. |
| Recursos | `MeditationScreen`, `MusicScreen`, `ChallengesScreen`, `TCCScreen` | Navegación consistente y control del contenido. |
| Apoyo | `SupportChatScreen`, `EmergencyScreen`, `TherapySessionScreen` | Acciones visibles y mensajes adecuados al contexto. |

Las variantes `_NEW` y `_SIMPLE` son alternativas de diseño; conviene elegir una versión principal antes de evaluar el flujo completo. Las funciones experimentales y la integración pendiente se describen en el README.

## Prueba práctica

Pedir a una persona que complete el cuestionario y encuentre su resultado sin instrucciones. Registrar dónde duda, qué espera que ocurra y si puede volver al inicio. La prueba de interfaz no sustituye una validación clínica.
