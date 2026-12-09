---
title: "Lección 10 - Repaso y próximos pasos"
description: "Resume el flujo de trabajo de Copilot CLI, las dos solicitudes de incorporación de cambios, las personalizaciones reutilizables y otros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Has utilizado GitHub Copilot CLI en un flujo continuo de Tailspin Toys. Has:

- preparado un Codespace, instalado Copilot CLI, explorado el proyecto y encontrado la incidencia de filtrado ya creada;
- añadido valoraciones por estrellas, revisado el resultado en un navegador reenviado y combinado manualmente tu primera solicitud de incorporación de cambios (PR);
- empezado con la incidencia de filtrado, definido el enfoque en el modo Plan, creado la característica en el modo Autopilot y revisado el trabajo en el modo Interactive;
- guiado al agente con instrucciones personalizadas, personalizado la habilidad existente `quality-checks` y utilizado esta habilidad para ejecutar pruebas unitarias, lint y comprobaciones de tipos;
- añadido el servidor Model Context Protocol (MCP) de Playwright y utilizado el navegador real para explorar el filtrado;
- creado y seleccionado un agente personalizado de control de calidad (QA) para evaluar los requisitos, la cobertura, los resultados de la habilidad y las pruebas del navegador;
- revisado el cambio completo de filtrado y autorizado Agent Merge para la PR de filtrado;
- explorado comandos de barra para el contexto, los modelos, el uso compartido y una delegación opcional al agente en la nube.

## Qué has entregado

El taller contiene dos hitos de PR, cada uno en su propia rama creada desde `main` actualizado:

1. **Valoraciones por estrellas:** muestra el `starRating` existente y un estado explícito de «sin valorar» en las tarjetas de juegos.
2. **Flujo de filtrado y calidad:** implementa el filtrado, actualiza las instrucciones y aplícalas a la característica, personaliza el informe de `quality-checks`, crea un perfil de QA e incluye las pruebas asociadas.

Desde la planificación del filtrado hasta la apertura de su PR, has utilizado la misma conversación y rama. Hemos reunido ese trabajo en una única PR para simplificar el taller.

## Distintos tipos de verificación

Has comprobado el código de varias maneras: pruebas automatizadas, tu propia inspección en el navegador y la exploración de Copilot a través de MCP. La habilidad `quality-checks` ejecutó pruebas unitarias, lint y comprobaciones de tipos y mostró los resultados con el nuevo formato. QA reunió esos resultados con una revisión de los requisitos y la cobertura de pruebas antes de crear la PR.

Las pruebas añadidas deben cubrir lagunas reales; una ejecución de QA que no necesite nuevas pruebas puede ser correcta. Revisa el código y las pruebas antes de autorizar la combinación y actualiza las pruebas afectadas después de realizar cambios.

## Buenas prácticas

El contexto y las herramientas que proporcionas a Copilot condicionan su trabajo. En este taller has actualizado instrucciones, personalizado una habilidad, creado un perfil de QA y configurado un servidor MCP. Reutiliza estas personalizaciones en distintas conversaciones y ajústalas a las necesidades de tu equipo. Las instrucciones establecen estándares, las habilidades describen tareas repetibles, los agentes personalizados definen funciones especializadas y los servidores MCP conectan herramientas externas. Revisa los cambios reales y los resultados de las herramientas, no solo el resumen del agente.

Adapta el **modo y el modelo** a la tarea. Utiliza **Plan** para pensar el enfoque antes de construir, **Interactive** para mantenerte al tanto de cambios concretos y **Autopilot** para tareas bien acotadas. Elige un modelo más rápido para modificaciones rutinarias y uno más capaz para trabajos complejos.

El contexto sigue siendo tan importante como la infraestructura. Describir claramente *qué* quieres construir, *por qué* y *cómo* cambia de forma significativa el resultado.

## Más por explorar

Ya has cubierto el flujo principal. Estas son otras funciones de la CLI que merece la pena conocer:

- `/review`, para pedir al agente de revisión de código que analice los cambios.
- `/rubber-duck`, para hablar de un problema y obtener otra perspectiva.
- `/fleet`, para orquestar subtareas independientes en paralelo.
- `/worktree`, para aislar una tarea independiente.
- `/delegate`, para enviar una tarea al agente de GitHub Copilot en la nube.

## Próximos pasos

La mejor manera de mejorar con cualquier herramienta es seguir utilizándola. Úsala para código de producción, para proyectos personales y para esa pequeña aplicación que llevas años pensando crear sin ponerte con ello. Comparte tus aprendizajes con el equipo y aprende de los demás. Y, como siempre, explora la documentación.

Si quieres ampliar Tailspin Toys desde el terminal, continúa con la serie opcional [Foundry Backer Concierge][foundry]. Para comparar otros entornos, explora el [taller de VS Code][vscode], el [taller de la aplicación GitHub Copilot][app] o el [taller del agente de GitHub Copilot en la nube][cloud].

## Recursos

- [Acerca de GitHub Copilot CLI][about-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]
- [Personalizar Copilot CLI][customize-cli]
- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
