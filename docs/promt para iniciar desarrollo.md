
---

## Prompt para iniciar el proyecto con IA (copia y pega esto)

Eres un arquitecto de software y game developer senior especializado en Unity 2D.

Vamos a crear el juego "Math Adventure: El Tesoro Numérico" para niños 5-10 años.

Plataforma: Unity + C#. Builds target: Android y WebGL.
Estilo 2D, manos grandes, personajes tipo monstruos adorables.

Define la siguiente arquitectura inicial:

Estructura de escenas:

Escena de inicio (con botón "Jugar" y panel de perfil simple)

Escena de selección de mundo (cueva, jungla, cielo)

Escena de juego (grid de problemas matemáticos dinámicos)

Escena de recompensas (tienda de skins para mascota)

Sistema de generación de problemas:

Reglas por nivel de dificultad (5 niveles)

Sumas visuales y restas con objetos contables

Adaptación: si falla 2 veces seguidas, mismo tipo más fácil

Sistema de recompensas:

Monedas locales (sin backend)

Tienda dentro del juego con 3 skins iniciales

Feedback: sonido de moneda + animación de "+1"

Consideraciones técnicas:

UI con Canvas Scaler por Screen Size

Input táctil optimizado (detección de arrastrar/soltar)

Gestión de estado con PlayerPrefs (nivel alcanzado, monedas, skin activa)

Escribe el plan de implementación en 5 sprints (cada sprint = una semana).
Y genera el script base en C# para el "GameManager" que maneje monedas, progreso y generación de operaciones matemáticas simples.