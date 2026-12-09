---
title: "Ejercicio 5: Iterar sobre el trabajo de GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisar el trabajo

A lo largo de este taller has trabajado con GitHub Copilot en varias tareas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Has pedido a Copilot que añada documentación al código, cree una sección de juegos relacionados para que el equipo de diseño pueda iterar sobre ella e implemente funciones de accesibilidad, incluidos los modos de alto contraste y claro. Vamos a explorar los cambios de código y, si hace falta, proporcionar comentarios a Copilot para mejorar el trabajo.

### Escenario

Como hemos señalado muchas veces, los fundamentos del diseño de software y de DevOps no cambian al incorporar IA generativa. Siempre debemos revisar el código generado y seguir nuestro proceso habitual de DevOps. Con esa idea, vamos a revisar las propuestas de GitHub Copilot para crear documentación, la sección de juegos relacionados y las funciones de accesibilidad antes de activar la revisión del resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

Como el agente en la nube realiza sus tareas de forma asíncrona y sin supervisión directa, se han establecido ciertas restricciones de seguridad para mantener todo protegido. Entre ellas:

- Copilot solo tiene acceso de lectura al repositorio y acceso de escritura **únicamente** a la rama que utilizará para el código.
- El agente en la nube se ejecuta dentro de GitHub Actions y crea un entorno separado y temporal para trabajar.
- Cualquier flujo de trabajo de GitHub Actions requiere la aprobación de una persona antes de ejecutarse.
- [El acceso a recursos externos está limitado de forma predeterminada][agent-firewall], incluidos los servidores MCP.

## Revisa la documentación generada

Empecemos explorando la primera solicitud de incorporación de cambios (PR) generada por el agente de GitHub Copilot en la nube: la incorporación de documentación al código. Realizarás esta tarea mediante la interfaz estándar de PR en GitHub.com.

> [!NOTE]
> Al explorar la PR puedes ver una advertencia indicando que GitHub Copilot está bloqueado por un firewall. Esto **se espera**, ya que Copilot tiene acceso limitado a recursos externos de forma predeterminada, incluidas las llamadas a servidores MCP externos. Si quieres, puedes [personalizar o desactivar el firewall del agente de GitHub Copilot en la nube][agent-firewall].

1. Vuelve a tu repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de solicitudes de incorporación de cambios.
3. Abre la solicitud titulada algo parecido a **Add missing documentation** o un título más específico.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud contendrá la marca **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos, así que puedes hacer una pausa o reflexionar sobre todo lo aprendido hasta ahora.

4. Cuando la solicitud esté lista, selecciona la pestaña **Files changed** y revisa los cambios.

    ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código recién actualizado, que incluye los comentarios TSDoc creados y otra documentación. Los cambios exactos variarán.

    Mientras revisas los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentario. Proceden de los archivos de instrucciones personalizados que revisaste al empezar el Ejercicio 2.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que muestra que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían pasar a la cola de comprobaciones de la solicitud. Si todo va bien, las comprobaciones del proyecto deberían aprobarse para la aplicación Astro única. Este proceso puede tardar unos minutos.

## Solicita cambios a GitHub Copilot

Trabajar con Copilot en una solicitud de incorporación de cambios no es un proceso unidireccional. También puedes etiquetar a Copilot en comentarios, como harías con otros miembros del equipo, dentro de la solicitud o en comentarios en línea del código. Copilot verá esos comentarios y iniciará otra sesión para resolverlos. Como los resultados no son deterministas, no podemos ofrecer un texto prescriptivo sobre qué pedir. Algunas ideas de cambios que puedes solicitar a Copilot son:

- Añadir encabezados de comentario al principio de cada archivo de código con una breve descripción de su propósito.
- Añadir comentarios TSDoc a archivos de TypeScript y Astro.
- Crear un README con una descripción de la estructura de la aplicación Astro.

1. Añade un comentario solicitando un cambio en la documentación generada y etiqueta a **@copilot**, como harías con cualquier usuario. Utiliza una de las ideas anteriores o otra propuesta que quieras aplicar al código.
2. Selecciona **View Session** para observar cómo Copilot realiza el trabajo. Verás que inicia una sesión nueva para aplicar las actualizaciones.
3. Puedes seleccionar **Back to pull request** para volver a la solicitud.

    ![Volver a la PR](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot haya completado los cambios, debería aparecer una confirmación nueva en la solicitud.
5. Selecciona la pestaña **Files changed** para revisar los cambios.

Puedes seguir iterando hasta quedar satisfecho. Cuando lo estés, puedes cambiar la PR de borrador a lista para revisión y combinarla con la rama principal.

![Cambiar la PR a lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la característica de juegos relacionados

Volvamos a la PR que Copilot generó para resolver la incidencia sobre mostrar juegos relacionados en la página de detalles del juego.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Show related games on the game details page** o un título más específico.
4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
6. Deberías ver un indicador que muestra que algunos flujos de trabajo esperan aprobación.
7. Si hay flujos de trabajo a la espera, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Los flujos de trabajo deberían pasar a la cola de comprobaciones de la solicitud. Si todo va bien, las comprobaciones del proyecto deberían aprobarse para la aplicación Astro única. Este proceso puede tardar unos minutos.
9. **Opcional:** también puedes cambiar a esta rama en tu Codespace para realizar una prueba manual de la característica de juegos relacionados. Navega a tu Codespace, abre el terminal y ejecuta los siguientes comandos (reemplaza `<branch-name>` por el nombre de la rama creada por Copilot, por ejemplo **copilot/fix-8**):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

¡Copilot ha creado la característica de juegos relacionados! Igual que antes, puedes trabajar de forma iterativa con el agente en la nube para solicitar actualizaciones. Por ejemplo, puedes pedir a Copilot que ajuste cuántos juegos relacionados se muestran o que garantice que se añadan encabezados de comentario y comentarios TSDoc. Recuerda que esta tarea se asignó **antes** de actualizar las instrucciones personalizadas. Igual que antes, puedes hacer estas solicitudes añadiendo un comentario nuevo en la pestaña **Conversation**, donde Copilot lo verá e iniciará una sesión nueva.

## Revisa las funciones de accesibilidad

Por último, revisemos las funciones de accesibilidad implementadas mediante el agente personalizado de accesibilidad. Esta PR debería incluir tanto el modo de alto contraste asignado en el Ejercicio 3 como el modo claro solicitado desde Mission control en el Ejercicio 4.

1. Vuelve a tu repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Selecciona la PR cuyo título sea parecido a **Add high contrast mode to website** o un título más específico.

> [!NOTE]
> Si Copilot todavía está trabajando en la tarea, la solicitud contendrá la marca **[WIP]**. En ese caso, espera a que Copilot termine el trabajo. Puede tardar unos minutos.

4. Selecciona la pestaña **Files changed** para revisar el código generado.
5. Revisa la implementación, prestando especial atención a:
   - Los componentes de interfaz del selector para cambiar entre modos.
   - El uso de almacenamiento local para conservar las preferencias del usuario.
   - Los cambios de CSS o estilos para los modos de alto contraste y claro.
   - Los atributos de accesibilidad (atributos ARIA, navegación con teclado, etc.).
   - El código JavaScript o TypeScript que gestiona el cambio de modo.

6. Cuando hayas revisado las actualizaciones y todo parezca correcto, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Deberías ver un indicador que muestra que algunos flujos de trabajo esperan aprobación.
8. Si hay flujos de trabajo a la espera, selecciona **Approve and run workflows**.

   ![Aprobación y ejecución de flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Los flujos de trabajo deberían pasar a la cola de comprobaciones de la solicitud. Si todo va bien, las comprobaciones del proyecto deberían aprobarse para la aplicación Astro única. Este proceso puede tardar unos minutos.
10. **Opcional:** puedes cambiar a esta rama en tu Codespace para probar manualmente las funciones de accesibilidad. Navega a tu Codespace, abre el terminal y ejecuta los siguientes comandos (reemplaza `<branch-name>` por el nombre de la rama creada por Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Después, inicia la aplicación y prueba los selectores de alto contraste y modo claro en el navegador para asegurarte de que funcionan como se espera y persisten al volver a cargar la página.

Observa cómo el agente personalizado de accesibilidad ayudó a orientar a Copilot para implementar estas funciones siguiendo las buenas prácticas de accesibilidad. Si detectas algún problema o mejora de accesibilidad, puedes etiquetar a **@copilot** en un comentario para solicitar actualizaciones, igual que hiciste con las PR anteriores.

## Ejercicio opcional: sigue delegando

El agente en la nube funciona mejor cuando puedes entregarle elementos reales del backlog y centrar tu atención en otra parte. Para adquirir el hábito, crea más incidencias en el repositorio y asígnalas a Copilot. Algunas ideas:

- Crear un formulario de interés de patrocinadores en la página de detalles del juego.
- Implementar paginación en la lista de juegos.
- Añadir validación de entrada y gestión de errores a los ayudantes de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. A lo largo de estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizados que incluye este repositorio** para ver después su efecto en el resultado del agente en la nube.
- **Has asignado incidencias al agente de GitHub Copilot en la nube** y has observado cómo configura su entorno, planifica y ejecuta el trabajo de forma asíncrona.
- **Has creado y utilizado un agente personalizado** para accesibilidad, que añadió los modos de alto contraste y claro.
- **Has utilizado la página de agentes de Copilot como punto de control** para supervisar y dirigir la sesión de accesibilidad mientras estaba en curso.
- **Has revisado e iterado sobre las solicitudes de incorporación de cambios del agente en la nube**, etiquetando a `@copilot` para solicitar cambios y aprobando flujos de trabajo.

## Revisión y próximos pasos

Has completado el recorrido del agente en la nube. Si quieres seguir explorando, los demás recorridos complementan lo que has practicado aquí:

- 🖥️ **[Recorrido de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración MCP directamente desde tu IDE.
- 💻 **[Recorrido de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades de agente, un agente QA personalizado, Playwright MCP, Agent Merge y un puente opcional `/delegate` hacia el agente en la nube.

En tu propio repositorio, prueba estas ideas como continuación:

- Asigna al agente en la nube una incidencia de refactorización o mejora de la cobertura de pruebas.
- Crea un agente personalizado para otro ámbito.
- Configura `copilot-setup-steps.yml` para una tecnología distinta.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas del flujo de configuración del agente de GitHub Copilot en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente de GitHub Copilot en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
