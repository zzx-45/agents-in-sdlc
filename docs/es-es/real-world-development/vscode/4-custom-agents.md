---
title: "Ejercicio 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## ¿Qué son los agentes personalizados?

Los [agentes personalizados][custom-agents-concept] de GitHub Copilot permiten crear asistentes de IA especializados adaptados a tareas o ámbitos concretos dentro de tu flujo de desarrollo. Al definir agentes mediante archivos Markdown en la carpeta `.github/agents` de tu repositorio, puedes proporcionar a Copilot instrucciones centradas, buenas prácticas, patrones de programación y conocimientos específicos del dominio que lo orienten para realizar determinados tipos de trabajo con mayor eficacia. Los equipos pueden incorporar su experiencia a agentes reutilizables: un agente de accesibilidad que imponga el cumplimiento de [WCAG][wcag], un agente de seguridad que siga prácticas de programación segura o un agente de pruebas que mantenga patrones de prueba coherentes.

Los agentes personalizados se definen mediante archivos Markdown en la carpeta `.github/agents` de tu proyecto o globalmente en `~/.copilot/agents`. Cada archivo tiene frontmatter YAML con al menos los campos `name` y `description`, seguidos de una solicitud Markdown que define el comportamiento, los conocimientos y las instrucciones del agente.

### Agentes personalizados frente a habilidades de agente

Existe cierta superposición lógica entre los agentes personalizados y las [habilidades de agente][agent-skills-concept]. Ambos se definen principalmente mediante archivos Markdown y explican a la IA cómo realizar operaciones. La forma más clara de diferenciarlos es que un **agente personalizado** es el trabajador y las **habilidades** son las herramientas.

Los agentes personalizados tienen su propia ventana de contexto y están preparados para orquestar habilidades e incluso otros agentes como parte de su trabajo. En este taller, el agente personalizado de accesibilidad revisa y actualiza el sitio conforme a las directrices de accesibilidad; como parte de ese trabajo puede invocar habilidades como una de flujo de trabajo de solicitudes de incorporación de cambios o una que ejecuta y gestiona pruebas.

> [!NOTE]
> No existe una única forma «correcta» de crear un agente personalizado. Como ocurre con cualquier herramienta de IA, prueba y repite el proceso para encontrar lo que funciona mejor en tus entornos y escenarios.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Escenario

Tailspin Toys se ha comprometido a garantizar que su plataforma de financiación colectiva sea accesible para todas las personas, independientemente de sus capacidades o preferencias visuales. Las opiniones recientes de usuarios han puesto de manifiesto que algunas personas tienen dificultades con el tema oscuro actual debido al contraste insuficiente entre el texto y los fondos. Para resolver este problema de accesibilidad, el equipo de diseño ha solicitado implementar un modo de alto contraste que las personas puedan activar y desactivar.

Como la accesibilidad es fundamental, quieres garantizar que se implemente lo antes posible. Utilizarás un agente personalizado para generar la funcionalidad.

En este ejercicio:

- revisarás un agente personalizado de accesibilidad existente;
- utilizarás el agente de accesibilidad en Copilot Chat para implementar un modo de alto contraste.

## Revisa el agente personalizado de accesibilidad

Ya se ha creado un agente personalizado para accesibilidad. Vamos a revisar su contenido para comprender cómo orientará a Copilot.

Vuelve a tu codespace, abre un terminal y cambia a una rama nueva creada desde `main` para el trabajo de accesibilidad. Así mantendrás separada la PR de filtrado del Ejercicio 3:

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. Abre `.github/agents/accessibility.md`.
2. Observa el frontmatter YAML con los campos `name` y `description`.

> [!CAUTION]
> El frontmatter con `name` y `description` es obligatorio para los agentes personalizados.

3. Después, examina y revisa las siguientes secciones, que destacan:
   - Las responsabilidades principales al generar código para un sitio web accesible.
   - Las buenas prácticas de accesibilidad.
   - Ejemplos de código en HTML, CSS y JavaScript.
   - Una lista de errores comunes.

## Utiliza el agente personalizado en Copilot Chat

VS Code muestra todos los agentes personalizados definidos en `.github/agents` en el menú desplegable de agentes de la parte inferior de la vista de Copilot Chat. Puedes seleccionar un agente personalizado para limitar la sesión de chat a las instrucciones y herramientas de ese agente.

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. Los modos y modelos varían en cada ejercicio; cada paso los indica donde corresponda.

1. Selecciona **Agent** en el menú desplegable de agentes de la vista de Chat si aún no está seleccionado.

   ![Captura que muestra el selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecciona el menú desplegable de agentes situado en la parte inferior de la vista de chat (muestra el agente activo; por defecto es **default**).
3. Selecciona **Accessibility agent** en la lista de agentes disponibles.
4. Envía al agente de accesibilidad la siguiente solicitud:

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat empezará a trabajar: explorará el código, propondrá cambios y aplicará modificaciones a los archivos del proyecto. Cada modificación aparecerá en línea en el chat con la ruta del archivo y una comparación.
6. Cuando se incorporen las modificaciones, el indicador **Files changed** se actualizará para mostrar el conjunto de archivos que el agente ha modificado.

> [!NOTE]
> Este proceso puede tardar unos minutos. Copilot está realizando cambios reales en el repositorio: editará archivos existentes, como componentes de Astro, CSS y las pruebas relacionadas, mientras trabaja.

Revisarás y dirigirás este trabajo en curso en el siguiente ejercicio.

## Resumen y próximos pasos

Esta lección ha explorado los [agentes personalizados][custom-agents] de GitHub Copilot, asistentes de IA especializados adaptados a tareas y ámbitos concretos. Con los agentes personalizados puedes incorporar la experiencia y los estándares de tu equipo a agentes reutilizables que orienten a Copilot para realizar determinados tipos de trabajo con mayor eficacia.

Has explorado estos conceptos:

- cómo se definen los agentes personalizados;
- cómo utilizar un agente personalizado en el modo agente de Copilot Chat.

A continuación, [supervisarás y dirigirás el trabajo del agente][next-lesson]: revisarás los cambios a medida que se producen y añadirás un selector de modo claro a la misma sesión.

## Recursos

- [Acerca de los agentes personalizados][custom-agents]
- [Crear agentes personalizados en tu IDE][creating-custom-agents-ide]
- [Agentes personalizados en VS Code][custom-agents-vscode]
- [Configuración de agentes personalizados][custom-agents-config]
- [Agentes personalizados en awesome-copilot][awesome-copilot-agents]

---

| [← Lección anterior: Probar tu característica con el servidor MCP de Playwright][previous-lesson] | [Siguiente lección: Supervisar y gestionar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
