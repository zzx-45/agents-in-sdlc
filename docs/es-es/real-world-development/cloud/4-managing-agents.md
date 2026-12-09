---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los últimos ejercicios has pedido a Copilot que se hiciera cargo de tres tareas distintas centradas en mejorar la experiencia de usuario y añadir funcionalidades. Aunque el agente de GitHub Copilot en la nube está diseñado para funcionar de forma asíncrona y autónoma, seguir el estado de esas tareas sigue siendo importante.

Dispones de varias herramientas para gestionar las tareas asignadas al agente en la nube, incluida [la página de agentes][agents-page] de GitHub.com. Desde este punto de control puedes ver todas las tareas de agentes que tienen solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso dirigir una sesión en curso para orientarla.

En esta lección:

- explorarás la página de agentes para supervisar las tareas del agente en la nube;
- dirigirás una sesión en curso para solicitar funcionalidades adicionales.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo ha pensado que sería buen momento para añadir también un modo claro. Como ya se está actualizando el estilo del sitio y añadiendo la funcionalidad del selector, parece lógico incluir también esta opción. Quieres dirigir el trabajo del agente para que añada el modo claro además del modo de alto contraste.

## Revisa las tareas del agente de GitHub Copilot en la nube

Veamos el estado actual de todas las tareas asignadas al agente en la nube.

1. Navega a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el lateral. Deberías ver las tareas asignadas a Copilot, entre ellas:
    - Actualizar la documentación del código.
    - Generar API para modificar juegos.
    - Añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas que ha realizado Copilot. Estas pueden incluir:
    - Crear una copia del código del repositorio.
    - Crear el entorno de Copilot.
    - Configurar servidores MCP.
    - Realizar distintos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos varían según el estado del trabajo de Copilot y el enfoque que haya utilizado.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece a la derecha. Permite ver la PR y los archivos modificados para una supervisión más detallada.

## Dirige al agente en la nube

Ahora que has visto las tareas activas, vamos a pedir a Copilot que incluya el selector de modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la incorporación del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha terminado la configuración y ha comenzado el trabajo. Sabrás que ha ocurrido cuando veas mensajes parecidos a los siguientes.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade la siguiente solicitud:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de una tarea del agente en la nube en la página de agentes con el cuadro de dirección de la sesión activa resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar la solicitud.
5. Observa cómo Copilot reconoce la solicitud y la incorpora a su flujo.

## Deja trabajar a Copilot

Igual que antes, Copilot empezará a trabajar en la tarea actualizada. Incorporará la nueva solicitud a su flujo después de completar la etapa concreta en la que estaba trabajando cuando enviaste el mensaje.

Como en ocasiones anteriores, tardará varios minutos, así que es un buen momento para hacer una pausa y reflexionar sobre todo lo aprendido y explorado hasta ahora.

## Resumen y próximos pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro de control para supervisar y orientar las tareas del agente de GitHub Copilot en la nube. Desde este punto de control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar el alcance o aportar indicaciones adicionales.

Has explorado estos conceptos:

- cómo usar Mission control y la página de agentes para supervisar las tareas del agente en la nube;
- cómo redirigir una sesión en curso para solicitar funcionalidades adicionales.

Mientras Copilot termina el trabajo de las funciones de accesibilidad, podemos volver nuestra atención a [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
