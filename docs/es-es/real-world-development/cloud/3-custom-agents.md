---
title: "Ejercicio 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados para tareas o ámbitos concretos dentro de tu flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` del repositorio, puedes proporcionar a Copilot instrucciones centradas, buenas prácticas, patrones de programación y conocimientos específicos del dominio que lo orienten para realizar determinados tipos de trabajo con mayor eficacia. Los equipos pueden incorporar su experiencia a agentes reutilizables: un agente de accesibilidad que imponga el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto o globalmente en `~/.copilot/agents`. Cada archivo tiene un frontmatter YAML con al menos un campo `name` y otro `description`, seguidos de una solicitud Markdown que define el comportamiento, los conocimientos y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierta superposición lógica entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente mediante archivos Markdown y explican a la IA cómo realizar operaciones. La forma más clara de diferenciarlos es que un **agente personalizado** es la persona trabajadora y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para orquestar habilidades e incluso otros agentes como parte de su trabajo. En este taller, el agente personalizado de accesibilidad revisa y actualiza el sitio conforme a las directrices de accesibilidad; como parte de ese trabajo puede invocar habilidades como una habilidad de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecute y gestione pruebas.

> [!NOTE]
> No existe una única forma «correcta» de crear un agente personalizado. Como ocurre con cualquier herramienta de IA, prueba y repite el proceso para encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

En este ejercicio explorarás:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

## Escenario

Tailspin Toys se ha comprometido a garantizar que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades o preferencias visuales. Las opiniones recientes de usuarios han puesto de manifiesto que algunas personas tienen dificultades con el tema oscuro actual debido al contraste insuficiente entre el texto y los fondos. Para resolver este problema de accesibilidad, el equipo de diseño ha solicitado implementar un modo de alto contraste que las personas puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres garantizar que la implementación sea lo más rápida posible. Utilizarás un agente personalizado para generar la funcionalidad.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado para accesibilidad. Revisemos su contenido para comprender cómo orientará a Copilot.

Vuelve a tu codespace y revisa el archivo del agente personalizado de accesibilidad:

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Después, examina y revisa las siguientes secciones, que destacan:
   - Las responsabilidades principales al generar código para un sitio web accesible.
   - Las buenas prácticas de accesibilidad.
   - Ejemplos de código en HTML, CSS y JavaScript.
   - Una lista de errores comunes.

## Crea y asigna una incidencia

Mission control es la ubicación central desde la que puedes trabajar con todos los agentes de tu entorno. Puedes asignar tareas al agente de GitHub Copilot en la nube, supervisarlas e incluso redirigirlas y aportar indicaciones adicionales. Empecemos asignando una tarea para crear el modo de alto contraste a Copilot.

1. Navega a tu repositorio.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de diálogo de creación de una incidencia.
4. Selecciona **Blank issue** para crear una incidencia vacía.
5. Establece el **Title** en `Add high contrast mode to website`.
6. Establece el **Description** en:

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. Selecciona **Create** para crear la incidencia.
8. En el lateral derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación.
9. Selecciona **Accessibility agent** en la lista de agentes personalizados.

    ![Captura de la asignación del agente en la nube, con el agente personalizado y Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecciona **Assign**.
11. ¡Copilot empezará a trabajar en la tarea en segundo plano!

## Resumen y próximos pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot: asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes incorporar la experiencia y los estándares de tu equipo a agentes reutilizables que orienten a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo asignar una tarea a un agente personalizado.

Mientras Copilot trabaja en la implementación del modo de alto contraste, podemos volver nuestra atención a [supervisar y dirigir la sesión del agente][next-lesson] desde Mission control.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Preparar el uso de agentes personalizados en tu organización][org-custom-agents]
- [Preparar el uso de agentes personalizados en tu empresa][enterprise-custom-agents]

---

| [← Lección anterior: Agente de GitHub Copilot en la nube][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
