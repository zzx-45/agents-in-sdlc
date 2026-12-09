---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Probablemente haya muy pocas organizaciones que no tengan problemas con la deuda técnica. Puede tratarse de incidencias de seguridad pendientes, código heredado que debe actualizarse o solicitudes de funcionalidades que llevan tiempo en el backlog porque no ha habido tiempo para implementarlas. El agente de GitHub Copilot en la nube está diseñado para realizar tareas como actualizar código y añadir funcionalidades de forma autónoma. Cuando el agente termina el trabajo, genera una PR en borrador lista para que la revise una persona desarrolladora. Esto permite delegar tareas tediosas, acelerar el proceso de desarrollo y liberar a las personas desarrolladoras para que se centren en aspectos de mayor alcance.

Con el agente de GitHub Copilot en la nube explorarás:

- cómo personalizar el entorno para generar código;
- cómo garantizar que las operaciones se realizan de forma segura;
- la importancia de acotar bien las incidencias;
- cómo asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere resolver parte de su deuda técnica. Las personas contratistas que crearon la primera versión del sitio dejaron la documentación en un estado poco adecuado, y, de hecho, casi no existe. Como primer paso, quieren añadir comentarios TSDoc a todas las funciones exportadas de la aplicación.

Además, el equipo de diseño está listo para mejorar el descubrimiento de juegos. Quieren que la página de detalles de cada juego muestre juegos relacionados, es decir, otros títulos de la misma categoría, para que las personas puedan seguir navegando. No necesitan una implementación pulida todavía; solo quieren algo que puedan utilizar para realizar pruebas de aceptación de la experiencia de usuario. Esta tarea es actualmente un bloqueo, aunque hay otras incidencias con mayor prioridad.

Ambas tareas son buenos ejemplos de trabajo que puede quedar aplazado rápidamente y que conviene asignar al agente de GitHub Copilot en la nube. El agente podrá trabajar de forma asíncrona y permitir que la persona desarrolladora se ocupe de otras tareas y vuelva después para revisar el trabajo de Copilot y comprobar que todo es correcto.

## Presentación del agente de GitHub Copilot en la nube

[El agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) puede realizar tareas en segundo plano, como lo haría una persona desarrolladora. Y, al igual que con una persona, puede trabajar de varias maneras, por ejemplo [asignando una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Cuando se le asigna una incidencia, Copilot crea una solicitud de incorporación de cambios en borrador para seguir su progreso, configura un entorno y empieza a trabajar. Puedes explorar su sesión mientras esté en ejecución o después de finalizarla. Cuando esté lista para que la revises, te etiquetará en la solicitud de incorporación de cambios.

## Importancia de las instrucciones bien acotadas

GitHub Copilot no contiene magia: no puedes saltarte el razonamiento. Incluso las operaciones aparentemente sencillas tienen complejidad si se examinan con detalle, así que [ten cuidado al acotar las tareas del agente de GitHub Copilot en la nube][cloud-agent-best-practices]. Trátalo como a un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por el uso de IA generativa.

## Instrucciones personalizadas de este repositorio

Los ejercicios anteriores presentaron las instrucciones personalizadas y cómo orientan a Copilot. Si ya has realizado el ejercicio práctico de instrucciones personalizadas, habrás visto `.github/copilot-instructions.md` en acción; si no, este es un buen momento para echarle un vistazo. Antes de asignar trabajo al agente en la nube, lee como referencia los archivos de instrucciones incluidos en el repositorio para identificar después su efecto.

Abre los siguientes archivos en la interfaz web de GitHub de tu repositorio o en un codespace si ya tienes uno ejecutándose:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las expectativas sobre las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas instrucciones a los archivos `**/*.test.ts`.

Cuando asignes la incidencia `Code lacks documentation` al agente en la nube en la siguiente sección, observa la solicitud de incorporación de cambios resultante: incluirá comentarios TSDoc, convenciones de TypeScript y encabezados de comentario, todos procedentes de estos archivos de instrucciones. Los volveremos a mencionar al revisar las PR en una lección posterior.

## Configura el entorno de desarrollo del agente de GitHub Copilot en la nube

Crear código, independientemente de quién lo haga, suele requerir un entorno concreto y ejecutar algunos scripts de configuración para garantizar que todo esté en buen estado. Lo mismo ocurre al asignar tareas a Copilot, que realiza el trabajo de forma similar a un ingeniero de software.

El agente en la nube utiliza [GitHub Actions][github-actions] para su entorno de trabajo. Puedes personalizar ese entorno creando un [flujo de trabajo de configuración especial][setup-workflow], configurado en `.github/workflows/copilot-setup-steps.yml`, que se ejecutará antes de que empiece a trabajar. Así podrá disponer de las herramientas de desarrollo y las dependencias necesarias. Esto ya está preconfigurado para el taller y permite que Copilot tenga acceso a Node.js, las dependencias del proyecto, los binarios del navegador para las pruebas de extremo a extremo y la base de datos SQLite migrada y poblada de la aplicación Astro:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Establece los permisos mínimos necesarios para los pasos. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si quieres clonar el repositorio como parte de los pasos de configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no clonas el repositorio en los pasos de configuración, Copilot lo hará automáticamente después de que terminen.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración de frontend y aplicación: Node.js (la aplicación completa ahora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y prepara la base de datos SQLite local para que las compilaciones y las pruebas tengan datos.
      - name: Set up the database
        run: npm run db:setup
```

Tiene el mismo aspecto que cualquier otro archivo de flujo de trabajo, pero tiene varios puntos clave:

- Contiene un único trabajo llamado `copilot-setup-steps`. GitHub Actions lo ejecuta antes de que Copilot empiece a trabajar en la solicitud de incorporación de cambios.
- Observa el desencadenador `workflow_dispatch`, que permite ejecutar el flujo de trabajo manualmente desde la pestaña **Actions** del repositorio. Es útil para comprobar que el flujo de trabajo funciona correctamente sin esperar a que se inicie desde Copilot.

## Añade documentación

Aunque todos entienden la importancia de la documentación, la mayoría de los proyectos tienen información obsoleta o carecen de ella por completo. Este tipo de deuda técnica suele quedar sin abordar, lo que ralentiza la productividad y dificulta mantener el código o incorporar a nuevas personas desarrolladoras al equipo. Por suerte, Copilot sobresale creando documentación y esta incidencia es perfecta para asignarla al agente de GitHub Copilot en la nube. Trabajará en segundo plano para generar la documentación necesaria. En un ejercicio posterior volverás para revisar su trabajo.

1. Navega a tu repositorio en github.com en una pestaña nueva del navegador.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para crear una incidencia vacía.
5. Establece el **Title** en `Code lacks documentation`.
6. Establece el **Description** en:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

  ![Detalles de asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la solicitud de incorporación de cambios recién generada, cuyo título será parecido a `[WIP]: Code lacks documentation`. Si no aparece una PR nueva en la lista, espera un momento y actualiza la ventana del navegador.
12. Después de unos minutos, verás que Copilot ha creado una lista de tareas.

> [!NOTE]
> Puede tardar varios minutos en aparecer la lista de tareas de Copilot en la PR. Copilot está creando el entorno (ejecutando el flujo de trabajo mencionado anteriormente), analizando el proyecto y determinando el mejor enfoque para resolver el problema.

13. Revisa la lista y las tareas que va a completar.
14. Desplázate por la cronología de la solicitud de incorporación de cambios y verás una actualización que indica que Copilot ha comenzado a trabajar en la incidencia.
15. Selecciona el botón **View session**.

  ![Vista de la sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Puede que tengas que actualizar la ventana para ver el indicador actualizado.

16. Observa que puedes desplazarte por la sesión en directo y ver cómo Copilot resuelve el problema: explora el código y comprende el estado, se detiene para razonar y decidir el plan apropiado y crea código.

Este proceso puede tardar varios minutos. Uno de los objetivos principales del agente de GitHub Copilot en la nube es permitirle realizar tareas de forma asíncrona y liberar tu atención para otras tareas. Vamos a aprovechar esa función asignando otra tarea al agente en la nube y centrando nuestra atención en escribir código para añadir funcionalidades a la aplicación.

## Añade una sección de juegos relacionados a la página de detalles

Como ya hemos señalado, una gran ventaja del agente de GitHub Copilot en la nube es la posibilidad de dividir el trabajo: tú puedes concentrarte en una serie de tareas mientras él se ocupa de otras. Aunque añadir una sección de juegos relacionados para el equipo de diseño no tenga por qué llevar mucho tiempo, ese tiempo puede utilizarse para otras tareas. Vamos a asignársela al agente de GitHub Copilot en la nube.

1. Vuelve a tu repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para utilizar la plantilla vacía.
5. Establece el **Title** en `Show related games on the game details page`.
6. Establece el **Description** en:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación.

  ![Asignación de Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, deberías ver un conjunto de 👀 en el primer comentario de la incidencia, lo que indica que Copilot está trabajando.

![Copilot utiliza el emoji de ojos para indicar que está trabajando](../../../_images/ex4-issue-eyes-emoji.png)

¡Copilot está trabajando diligentemente en tu segunda solicitud! El agente de GitHub Copilot en la nube funciona de forma similar a un ingeniero de software, así que no hace falta supervisarlo activamente; basta con revisar el resultado cuando haya terminado. Ahora centraremos nuestra atención en crear y utilizar agentes personalizados.

## Resumen y próximos pasos

Esta lección ha explorado [el agente de GitHub Copilot en la nube][copilot-agents]. Con el agente en la nube puedes asignar incidencias a Copilot para que las resuelva de forma asíncrona. Puedes usarlo para resolver deuda técnica, crear nuevas funcionalidades o migrar código de un framework a otro.

Has explorado estos conceptos:

- cómo personalizar el entorno para generar código;
- cómo garantizar que las operaciones se realizan de forma segura;
- la importancia de acotar bien las tareas;
- cómo asignar incidencias a Copilot.

Mientras el agente en la nube trabaja diligentemente en segundo plano, podemos volver nuestra atención a crear y utilizar agentes personalizados. [El agente de GitHub Copilot en la nube también puede utilizar servidores MCP][cloud-agent-mcp] y dispone de instrucciones personalizadas, que hemos explorado en módulos anteriores.

## Recursos

- [Acerca del agente de GitHub Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de trabajo de configuración del agente de GitHub Copilot en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
