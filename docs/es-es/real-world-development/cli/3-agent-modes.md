---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Utiliza Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia y el modo Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos añadiendo una característica pequeña al proyecto. Sin embargo, los cambios mayores requieren un proceso más sólido. Por suerte, GitHub Copilot CLI está diseñado para trabajar con el flujo existente de una organización y garantizar que construyamos las cosas correctas del modo adecuado. Esta es la primera de varias lecciones en las que seguirás un proceso típico de desarrollo dirigido por agentes: empezarás con una incidencia para generar una nueva característica y te asegurarás de que el código sea válido, la característica se comporte como se espera y termine combinándose correctamente.

> [!NOTE]
> Utilizarás la misma conversación y rama mientras continúes con el flujo de la característica. Normalmente tendrías ramas o PR diferentes para los distintos tipos de archivo, pero usaremos un atajo para centrarnos en los conceptos principales.

Para empezar, en esta lección:

- iniciarás una nueva conversación de Copilot desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la nueva característica con el modo Autopilot;
- revisarás el código;
- validarás la característica manualmente en un navegador reenviado.

A medida que continúes con esta característica, actualizarás las instrucciones del repositorio, personalizarás la habilidad existente `quality-checks`, añadirás la validación con MCP, crearás un agente QA y abrirás la PR de la característica.

## Escenario

El catálogo de Tailspin Toys crece y las personas visitantes necesitan reducir los juegos por categoría y editor. La incidencia del backlog describe la característica, pero algunos detalles, como la combinación de categorías, requieren un acuerdo antes de empezar a programar. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Antecedentes

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos. De hecho, los hace aún más importantes. La mayoría de los desarrolladores siguen un flujo parecido a este:

1. Empezar con una incidencia registrada que describe lo que hay que hacer.
2. Crear un plan de lo que hay que construir.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Una vez revisado el código y superado el proceso de integración continua, combinar el código.

> [!NOTE]
> Según tu equipo y organización, los detalles concretos variarán. Pero la mayoría serán una variante del esquema anterior.

Si sigues este enfoque estándar, te aseguras de que el código generado por la IA cumple los requisitos establecidos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla cuánto margen de autonomía tiene el agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar entre modos:

- **Interactive**: tú y el agente trabajáis juntos. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente crea primero un plan y no puede editar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma: escribe código, ejecuta pruebas y repite el ciclo hasta completar la tarea.

Empieza en el modo Plan, revisa el plan y utiliza Autopilot para implementarlo.

## Empieza desde la incidencia

Antes de empezar a trabajar en el filtrado, vuelve a tu Codespace y asegúrate de que el repositorio y el terminal estén preparados.

1. Vuelve a tu Codespace. Si está detenido, reinícialo antes de continuar.
2. Confirma que la PR de valoraciones por estrellas está combinada.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el trabajo de filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las teclas de dirección para resaltar la incidencia titulada **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadir la incidencia a la solicitud y volver a la pestaña **Session**.

Observa cómo la solicitud comienza ahora con `#7` (o un número parecido). El carácter `#` permite incorporar una incidencia o solicitud de incorporación de cambios (PR) de GitHub al contexto.

## Planifica la característica de filtrado

La planificación te permite definir el enfoque de implementación de una característica o de las tareas antes de entregarlas a Copilot. Siempre es una buena idea dedicar un poco de tiempo a planificar cuando el trabajo es complejo. Vamos a cambiar al modo Plan y pedir a Copilot que cree el plan.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para cambiar al modo Plan. Confirma que el indicador de modo situado debajo de la solicitud muestra **Plan**.
2. Después de la referencia a la incidencia añadida en el paso anterior, introduce la siguiente solicitud:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot empieza a elaborar el plan. Primero explorará el proyecto y, después, determinará el mejor enfoque.

3. Durante el proceso, Copilot puede hacer preguntas sobre el funcionamiento de las capacidades de filtrado. Respóndelas según tus preferencias. Aquí no hay respuestas incorrectas.
4. Cuando el plan esté completo, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Desplázate hacia arriba y hacia abajo para revisar el plan.
6. Pide a Copilot que revise cualquier parte del plan que no coincida con tus decisiones.

## Aprueba Autopilot

Ahora que el plan está escrito y revisado, es hora de implementarlo. Vamos a dejar que Copilot haga su trabajo con Autopilot.

Autopilot permitirá a Copilot iterar sobre el problema hasta que considere que está completo.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción con una etiqueta similar en la versión que tengas instalada.
2. Confirma que el indicador de modo situado debajo de la solicitud muestra **Autopilot**.
3. Observa cómo Copilot itera sobre el plan establecido, genera el código y ejecuta las pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación inmediatamente, así que revisa el plan primero. Si Copilot informa de que faltan dependencias o de un conflicto de puertos, resuelve el problema de configuración antes de considerar completas las comprobaciones.

## Revisa y verifica la implementación

Una vez generado el código, debe revisarse antes de combinarlo, igual que cualquier otro código. Vamos a revisar el código y ejecutar el sitio para asegurarnos de que todo se ve bien.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para entrar en el modo Interactive. Confirma que el indicador ya no muestra **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación del filtrado y las pruebas.
3. Compara el resultado con la incidencia y las decisiones tomadas durante la planificación.
4. Una vez revisado el código, pulsa <kbd>Esc</kbd> para salir de la vista de diferencias.
5. Revisa la salida de las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

Vale, el código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como hicimos antes y abrir el sitio mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba el filtrado por categoría, el filtrado por editor y las combinaciones acordadas en el plan.
4. Confirma que el restablecimiento y el comportamiento sin resultados coinciden con la incidencia y tus decisiones.
5. Vuelve a tu Codespace y pide a Copilot que detenga el servidor de desarrollo iniciado.

## Resumen y próximos pasos

Has utilizado distintos modos de conversación para crear y revisar una característica. En esta lección:

- has iniciado una nueva conversación de Copilot desde una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la nueva característica con el modo Autopilot;
- has revisado el código;
- has validado manualmente la característica en un navegador reenviado.

A continuación, profundizaremos un poco más en la generación de código para garantizar que siga las prácticas documentadas mediante [las instrucciones personalizadas][next-lesson].

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
