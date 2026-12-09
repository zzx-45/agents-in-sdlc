---
title: "Lección 8 - Crear y combinar la PR de la característica"
description: "Revisa el filtrado, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas juntos, después crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de las instrucciones, la actualización de la habilidad, el perfil de control de calidad (QA) y las pruebas se han guardado en una rama. Ahora puedes revisar juntos todos esos cambios y abrir una solicitud de incorporación de cambios. Tú combinaste por tu cuenta la solicitud de las valoraciones por estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la característica, las actualizaciones de las instrucciones, la actualización de la habilidad y el agente QA en varias PR. Para simplificar el taller, hemos mantenido todo el flujo de filtrado y calidad en una conversación y una rama, de modo que todo ese trabajo se incluya en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación;
- inspeccionarás el cambio completo de la característica y las pruebas de verificación;
- crearás la PR del filtrado;
- habilitarás Agent Merge solo después de la revisión y confirmarás que se ha combinado la PR.

## Escenario

A lo largo del flujo de filtrado has utilizado Copilot para planificar, implementar y verificar una característica. Ahora Tailspin Toys quiere automatizar el resto del trabajo de la PR manteniendo bajo control del desarrollador la autorización de combinación.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de cambios. Cuando lo habilitas, Copilot resuelve los bloqueos de la PR —corrige las comprobaciones fallidas de integración continua (CI), responde a los comentarios de revisión y reorganiza la rama cuando hace falta— y, después, habilita la combinación automática de GitHub cuando el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** tú mismo. Agent Merge puede asumir esa responsabilidad. Revisa el trabajo y decide si está listo antes de habilitar Agent Merge.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado, revisémoslo en conjunto, creemos la PR y dejemos que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente introduciendo `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una nueva PR mediante el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la PR. Cuando todo haya finalizado correctamente, realizará la combinación.
7. Comprueba que ves un mensaje de Copilot parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no elude aprobaciones obligatorias, protecciones de rama, colas de combinación, configuraciones del repositorio ni permisos que falten. Si está bloqueado, lee el motivo indicado y realiza manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y próximos pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación de código, las pruebas y la validación del código, y ahora el proceso de solicitudes de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación;
- has inspeccionado el cambio completo de la característica y las pruebas de verificación;
- has creado la PR del filtrado;
- has habilitado Agent Merge solo después de la revisión y confirmado que se ha combinado la PR.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para el contexto, los modelos, el uso compartido y una delegación opcional al agente en la nube.

## Recursos

- [Gestionar solicitudes de incorporación de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
