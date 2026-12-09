---
title: "Lección 7 - Crear y utilizar un agente QA"
description: "Crea un agente personalizado de QA que combine los requisitos de la incidencia, la habilidad quality-checks y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Has utilizado la habilidad `quality-checks` para ejecutar comprobaciones automatizadas y Playwright MCP para observar la experiencia de filtrado en un navegador. Ahora reunirás esas capacidades en un agente personalizado con un proceso de QA claramente definido.

En esta lección:

- explorarás cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- crearás e inspeccionarás un perfil reutilizable de control de calidad;
- seleccionarás el agente QA y revisarás sus resultados frente a la incidencia de filtrado.

## Escenario

Tailspin Toys quiere una revisión coherente de los requisitos, la calidad del código, las comprobaciones automatizadas, la cobertura de pruebas y el comportamiento del navegador antes de abrir una solicitud de incorporación de cambios (PR). Un agente personalizado puede coordinar ese proceso de QA y proporcionar un informe reutilizable.

## ¿Qué es un agente personalizado?

Un agente personalizado es una versión especializada de Copilot definida en un perfil Markdown. El perfil describe el propósito del agente, sus instrucciones y las herramientas disponibles. En este taller, definirás una función de QA en `.github/agents/qa.agent.md` y la seleccionarás en Copilot CLI.

Las personalizaciones utilizadas tienen funciones diferentes. Las instrucciones del repositorio describen los estándares del equipo. La habilidad `quality-checks` agrupa comprobaciones repetibles. Playwright MCP proporciona herramientas del navegador. El perfil de QA indica a Copilot cómo utilizar esas capacidades para evaluar los requisitos y comunicar los resultados. No los sustituye ni requiere otra conversación.

## Crea el perfil de QA

Antes de abrir la PR de la característica, pedirás a Copilot que cree un perfil reutilizable de QA. El perfil definirá tanto las comprobaciones que realiza QA como los límites que debe respetar.

1. Vuelve a tu Codespace y confirma que la conversación de filtrado está en el modo Interactive.
2. Pide al agente predeterminado que cree el nuevo agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Inspecciona el perfil

Antes de utilizar el nuevo agente, revisa su perfil para confirmar que Copilot ha recogido el flujo de QA previsto y sus límites. Así se evita que un agente incompleto o demasiado amplio cambie la característica cuando lo único que quieres es verificarla.

1. Introduce `/diff` y abre `.github/agents/qa.agent.md`.
2. Lee el frontmatter. El campo `description` es obligatorio; `name` es opcional, pero incluirlo proporciona al agente un nombre visible claro.
3. Lee las instrucciones del perfil y confirma que QA empieza por los requisitos, sigue las instrucciones del repositorio, ejecuta la habilidad `quality-checks` y utiliza Playwright MCP.
4. Confirma que QA muestra las pruebas que respaldan cada resultado, pide permiso antes de modificar el código de implementación y no confirma cambios ni abre solicitudes de incorporación de cambios.
5. Si el perfil generado omite alguna de estas responsabilidades o límites, pide al agente predeterminado que lo revise antes de continuar.

## Ejecuta QA frente a la incidencia

Copilot CLI carga los agentes del proyecto al iniciar una conversación. Reanuda la misma conversación de filtrado después de crear el perfil y, después, selecciona QA para que pueda utilizar la incidencia y las decisiones de planificación que ya están en el contexto.

1. Habilita el agente con la siguiente solicitud:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como acabas de crear el agente, es posible que aún no aparezca en la lista de agentes disponibles. Sí está disponible y el comando anterior lo activará.

2. Utiliza la siguiente solicitud para pedir al agente QA que revise la característica:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. ¡El agente QA empieza a trabajar!
4. Revisa el informe que proporciona cuando termina.

## Resumen y próximos pasos

Has añadido una función especializada reutilizable al flujo de trabajo y has revisado su trabajo. En esta lección:

- has explorado cómo un agente personalizado trabaja con instrucciones, habilidades y herramientas MCP;
- has creado e inspeccionado un perfil reutilizable de control de calidad;
- has seleccionado el agente QA y has revisado sus resultados frente a la incidencia de filtrado.

Ahora tienes lista la implementación, la actualización de la habilidad, el perfil de QA, las pruebas y el informe de verificación para revisarlos. A continuación, [reunirás todos esos elementos en una PR de la característica y utilizarás Agent Merge][next-lesson].

## Recursos

- [Crear agentes personalizados para Copilot CLI][create-agents]
- [Configuración de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
