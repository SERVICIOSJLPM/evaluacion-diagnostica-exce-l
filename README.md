# Evaluación Diagnóstica: Excel Básico - Nivel Práctico

Este proyecto corresponde a una evaluación diagnóstica de **Microsoft Excel Básico - Nivel Práctico**, con 25 preguntas de selección múltiple basadas en situaciones reales de uso de Excel.

Cada pregunta vale 4 puntos para un total de 100 puntos. Al finalizar, el sistema entrega puntaje porcentual, número de respuestas correctas y un nivel de desempeño con una recomendación.

---

## Archivos incluidos

- `index.html`  
  Página principal de la evaluación diagnóstica. Contiene:
  - Estructura visual en TailwindCSS (CDN).
  - Iconos con Font Awesome (CDN).
  - Lógica JavaScript para:
    - Cargar las 25 preguntas.
    - Capturar respuestas.
    - Calcular el puntaje.
    - Mostrar resultados y retroalimentación.

---

## Requisitos

- Navegador web moderno (Chrome, Edge, Firefox, etc.).
- Conexión a Internet para cargar:
  - TailwindCSS desde CDN.
  - Font Awesome desde CDN.

> Si se desea usar completamente **offline**, será necesario descargar y servir los recursos CSS/JS de forma local y ajustar las URLs en el `<head>` de `index.html`.

---

## Cómo usar la evaluación

1. Coloca el archivo `index.html` (y este `README`) en una carpeta.
2. Abre `index.html` en tu navegador (doble clic o desde un servidor web).
3. Responde las 25 preguntas seleccionando una alternativa por cada situación.
4. Haz clic en **"Finalizar Evaluación"**.
5. Se mostrará:
   - Porcentaje de logro (%).
   - Número de respuestas correctas.
   - Nivel de desempeño (Excelente, Muy Bueno, Bueno, Regular, Necesita Mejora).
   - Recomendación formativa.
   - Revisión detallada pregunta por pregunta, con explicación.

---

## Personalización

Si quieres adaptar esta evaluación a otros contenidos:

- Edita el arreglo `questions` dentro del `<script>` de `index.html`.
- Cada objeto de pregunta tiene la siguiente estructura:

  ```js
  {
      id: 1,
      scenario: "Texto de la situación práctica...",
      question: "Texto de la pregunta...",
      options: [
          "Opción A",
          "Opción B",
          "Opción C",
          "Opción D"
      ],
      correct: 1, // índice de la opción correcta (0, 1, 2 o 3)
      explanation: "Explicación que se muestra en la retroalimentación."
  }
  ```

- Puedes:
  - Cambiar textos de `scenario`, `question`, `options` y `explanation`.
  - Agregar o quitar preguntas (respetando la estructura del arreglo).
  - Ajustar los mensajes de nivel de desempeño en la función `showResults()`.

---

## Uso en plataformas educativas

- Este `index.html` puede:
  - Subirse como **recurso HTML** en plataformas como Moodle (archivo .zip con `index.html` como archivo de inicio).
  - Incrustarse en un iframe en otras plataformas.
- Si deseas convertirlo a **SCORM**, será necesario:
  - Crear el `imsmanifest.xml`.
  - Definir el `index.html` como `launch file`.
  - Agregar la API SCORM correspondiente y las llamadas de reporte.

*(Este paquete actual es solo HTML autónomo, sin lógica SCORM incluida.)*

---

## Autor / Notas

- Estructura didáctica pensada para cursos de nivel básico de Excel.
- Puede ser reutilizado y adaptado para distintos OTEC, diplomados o cursos de formación laboral.
