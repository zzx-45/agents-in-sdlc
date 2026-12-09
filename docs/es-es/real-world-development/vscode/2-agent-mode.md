---
title: "Ejercicio 2 - Añadir nuevas funciones con el modo agente de Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Las actualizaciones más simples de una aplicación suelen requerir modificar varios archivos y realizar operaciones como ejecutar pruebas. Como persona desarrolladora, tu flujo implica localizar todos los archivos necesarios, hacer los cambios, ejecutar las pruebas, depurarlas, averiguar qué archivo se ha dejado sin actualizar, hacer otra modificación... La lista sigue.

Aquí es donde entra en juego el modo agente de Copilot.

El modo agente de Copilot está diseñado para actuar de forma más autónoma en tu IDE. Se comporta de manera similar a una persona desarrolladora: empieza explorando la estructura del proyecto, realiza las actualizaciones necesarias, ejecuta tareas como las pruebas y corrige automáticamente los errores que encuentra. Vamos a explorar cómo puedes usar el modo agente para introducir nuevas funciones en el sitio.

> [!NOTE]
> Aunque los nombres sean similares, el modo agente y el agente en la nube están pensados para experiencias distintas. El modo agente realiza tareas dentro de tu IDE y permite ciclos rápidos de interacción y retroalimentación. El agente en la nube actúa como compañero de programación y trabaja de forma asíncrona, como una persona del equipo, interactuando contigo mediante incidencias y solicitudes de incorporación de cambios.

En este ejercicio aprenderás cómo:

- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- el modo agente de GitHub Copilot puede implementar nuevas características en la interfaz y la capa de datos;
- revisar los cambios y las pruebas generados por el modo agente antes de combinarlos en el código.

## Escenario

A medida que crece la lista de juegos, quieres permitir que las personas usuarias filtren por categoría y editor. Ya has añadido un ayudante de editores en el ejercicio anterior y ahora completarás el trabajo restante de la capa de datos, la interfaz y las pruebas con el modo agente de Copilot.

## Ejecuta el sitio web de Tailspin Toys

Antes de hacer cambios, vamos a explorar el sitio web de Tailspin Toys para comprender su funcionalidad actual.

El sitio es una plataforma de financiación colectiva para juegos de mesa con temática de desarrollo. Permite listar juegos y mostrar detalles sobre ellos. Es una aplicación Astro única que representa las páginas como HTML estático durante la compilación. Las páginas consultan directamente una base de datos SQLite local en su frontmatter mediante Drizzle ORM: no hay una API backend separada ni un framework de interfaz de usuario en el cliente. Los ayudantes reutilizables de acceso a datos viven en `src/lib/` y cualquier interactividad se añade mediante un pequeño elemento Astro `<script>` con ámbito limitado que utiliza API DOM estándar.

### Inicia el sitio web

Para facilitar la ejecución del sitio web, existe una tarea `npm run dev` que inicia el único servidor de desarrollo de Astro. Puedes ejecutarla en tu GitHub Codespace siguiendo estos pasos:

1. Vuelve a tu codespace. Deberías haber vuelto a `main` después del ejercicio anterior.
2. Abre una ventana nueva del terminal dentro de tu Codespace pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva para este trabajo de filtrado:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Ejecuta el siguiente comando para iniciar el sitio web:

   ```bash
   npm run dev
   ```

   Cuando el servidor de desarrollo de Astro esté listo, deberías ver un mensaje con la URL, parecido al siguiente:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Si se abre un cuadro de diálogo para abrir una ventana del navegador en `http://localhost:4321`, ciérralo seleccionando la **x**.

5. Abre el sitio manteniendo pulsadas las teclas <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) y seleccionando la dirección del servidor de Astro `http://localhost:4321` en el terminal.

> [!NOTE]
> Cuando utilizas un codespace, al seleccionar un enlace a la URL localhost desde el terminal del Codespace se redirige automáticamente a `https://<nombre-de-tu-codespace>-4321.app.github.dev/`. Este es un túnel privado hacia tu codespace, que ahora aloja el servidor web.

### Explora el sitio web

Cuando el sitio esté en ejecución, puedes explorar su funcionalidad. Las funciones principales son:

- **Página principal**: muestra una lista de juegos de mesa con títulos, imágenes y descripciones.
- **Página de detalles del juego**: al seleccionar un juego, se abre una página de detalles con más información sobre el juego, incluido su título, descripción, editor y categoría.

## Explora el backlog con Copilot

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. Los modos y modelos varían en cada ejercicio; cada paso los indica donde corresponda.

La implementación inicial del sitio es funcional, pero queremos mejorarla añadiendo nuevas capacidades. Empecemos revisando el backlog. Cuando configuraste el proyecto a partir de la plantilla, se creó automáticamente un backlog de incidencias. Pide a GitHub Copilot que te muestre esos elementos.

1. Selecciona **Agent** en el menú desplegable de agentes de la vista de Chat. El agente **Agent** planifica e implementa cambios en varios archivos de forma autónoma, ejecuta comandos de terminal e invoca herramientas.

   ![Captura que muestra el selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona **Claude Sonnet 4.5** en la lista de modelos disponibles.

> [!CAUTION]
> Las personas autoras de este taller no indican una preferencia por un modelo concreto. Al crear el taller utilizamos Claude Sonnet 4.5 y, por ello, lo incluimos en las instrucciones. Esperamos que las sugerencias de código sean relativamente coherentes y permitan una buena experiencia. Sin embargo, como los LLM no son deterministas, es posible que las sugerencias difieran de lo indicado en el taller. Esto es completamente normal y esperado.

> [!NOTE]
> Debido a la naturaleza probabilística de los LLM, Copilot puede utilizar un comando MCP distinto, pero debería poder completar la tarea.

3. Pregunta a Copilot por el backlog de incidencias enviando la siguiente solicitud:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecciona **Continue** para ejecutar el comando que lista todas las incidencias.
5. Revisa la lista de incidencias generada.

Observa cómo Copilot incluso ha priorizado los elementos en función de los que considera más útiles para la persona usuaria.

## Revisa los archivos de instrucciones

Antes de activar el agente para generar el código, conviene revisar el archivo de instrucciones que utilizarás para proporcionar contexto a Copilot. Vas a aprovechar el archivo de [interfaz de usuario (UI)][ui-instructions], que contiene información sobre cómo abordar la incorporación de funcionalidades al sitio.

1. En tu codespace, navega a `.github/instructions/ui.instructions.md`.
2. Observa la orientación general sobre cómo añadir funcionalidades. Incluye:
   - Una descripción de la arquitectura.
   - Principios de diseño de componentes, facilidad de prueba y accesibilidad.
   - Enlaces a archivos de instrucciones específicos para varios tipos de archivo, incluidos:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Los archivos de instrucciones permiten hacer referencia tanto a otros archivos de instrucciones como a archivos del proyecto. Las rutas son relativas a la ubicación del archivo de instrucciones. Esto permite reutilizar información, dividir instrucciones complejas en partes manejables y proporcionar ejemplos y plantillas.

## Implementa la funcionalidad de filtrado

Para completar el filtrado hacen falta al menos tres cambios distintos en la aplicación:

- añadir o mejorar la lógica restante de filtrado en la capa de datos (`src/lib/`);
- añadir o actualizar las pruebas del comportamiento de filtrado;
- actualizar la página de listado de juegos para incorporar la interfaz de filtrado.

Además, las pruebas deben ejecutarse y aprobar antes de combinar todo en el código. ¡El modo agente de Copilot puede realizar estas tareas por ti! Vamos a añadir la funcionalidad.

1. Puedes continuar en la conversación actual con Copilot o iniciar una nueva seleccionando **New Chat**.
2. Selecciona **Add Context**, **Instructions** y **ui** como archivo de instrucciones.

   ![Captura de ejemplo de la selección del archivo de instrucciones de UI](../../../_images/ex3-select-instructions-file.png)

3. Asegúrate de que **Agent** sigue seleccionado en el menú desplegable de agentes de la vista de Chat.

   ![Captura que muestra el selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Asegúrate de que **Claude Sonnet 4.5** sigue seleccionado como modelo.
5. Pide a Copilot que implemente la funcionalidad basándose en la incidencia relacionada del backlog mediante la siguiente solicitud:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observa cómo Copilot empieza explorando el proyecto y localizando los archivos asociados con la funcionalidad deseada. Encontrará tanto los ayudantes de la capa de datos como la interfaz y las pruebas. Después empezará a modificar los archivos y ejecutar las pruebas.

   ![Captura que muestra a Copilot explorando los archivos del proyecto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Verás que Copilot realiza varias tareas: explorar el proyecto, modificar archivos y ejecutar pruebas. Puede tardar unos minutos según la complejidad de la tarea y del código. Durante el proceso pueden aparecer los botones **Keep** y **Undo** en el editor de código. Cuando Copilot termine, tendrás un control **Keep** o **Undo** para todos los cambios, así que no hace falta seleccionarlos mientras el trabajo está en curso.

7. Cuando Copilot lo solicite, selecciona **Continue** para ejecutar las pruebas.

   ![Captura del cuadro de diálogo del panel de Copilot Chat que pide confirmar que puedes ejecutar pruebas](../../../_images/ex3-agent-mode-run-tests.png)

8. Puede haber pausas y algunas pruebas pueden fallar durante el proceso. ¡No pasa nada! Copilot alterna entre generación de código y pruebas hasta completar la tarea y no detectar errores.

   ![Captura de una sesión completa de Chat con el modo agente de Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explora el código generado para detectar posibles problemas.

> [!CAUTION]
> Recuerda que siempre es importante revisar el código generado por Copilot o por cualquier herramienta de IA.

10. Vuelve al navegador con el sitio en ejecución. Explora la nueva funcionalidad.
11. Cuando hayas confirmado que todo funciona y hayas revisado el código, selecciona **Keep** en la ventana de Copilot Chat.

## Resumen y próximos pasos

¡Enhorabuena! En este ejercicio has explorado cómo utilizar el modo agente de GitHub Copilot para añadir nuevas capacidades al sitio web de Tailspin Toys. Hemos aprendido cómo:

- el modo agente de GitHub Copilot puede implementar nuevas características en la interfaz y la capa de datos;
- el modo agente de Copilot puede explorar el proyecto, identificar los archivos relevantes y realizar cambios coordinados;
- revisar los cambios y las pruebas generados por el modo agente antes de combinarlos en el código.

Ahora [prueba tu característica con el servidor MCP de Playwright][next-lesson] y abre una solicitud de incorporación de cambios.

### Ejercicio de exploración adicional: implementar paginación

A medida que crezca la lista de juegos será necesario habilitar la paginación. Aplicando las habilidades aprendidas en este ejercicio, pide a Copilot que actualice el sitio para implementar paginación. Algunas consideraciones:

- sigue las buenas prácticas existentes, incluidos los archivos de instrucciones;
- decide cómo quieres implementar la paginación y si deseas permitir que la persona usuaria seleccione el tamaño de página o que sea fijo;
- al crear la solicitud, proporciona a Copilot la orientación necesaria para crear la implementación como deseas;
- puede que tengas que iterar con GitHub Copilot, pedir cambios y aportar contexto. Ese es el flujo normal de trabajo con Copilot.

## Recursos

- [Modos Preguntar, Editar y Agente de Copilot: qué hacen y cuándo utilizarlos][choose-mode]
- [Modo agente en VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
