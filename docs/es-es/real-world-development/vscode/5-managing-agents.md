---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas GitHub Copilot en el modo agente, trabaja de forma autónoma: explora el código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo ocurre en tu equipo en tiempo real, Copilot Chat en VS Code ofrece una vista continua de cada llamada a herramientas y de cada modificación de archivo. Puedes revisar cada comparación en línea, aceptar o rechazar cambios individuales y dirigir la conversación con solicitudes de seguimiento para ajustar el trabajo sin salir del editor.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones de archivo propuestas;
- dirigirás al agente durante la sesión para añadir un selector de modo claro junto al de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha solicitado una mejora adicional: también quiere un selector de modo claro para las personas que consideran el tema predeterminado demasiado oscuro. En lugar de empezar una conversación nueva desde cero, dirigirás la sesión existente para ampliar el trabajo.

## Supervisa el progreso de Copilot

La vista de Copilot Chat muestra cada paso que realiza el agente: archivos que explora, comandos que ejecuta y modificaciones que propone. Cada modificación aparece en línea en el chat con una comparación y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del Ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada a herramientas. Verás lecturas de archivos, modificaciones y cualquier comando de terminal que pida ejecutar.
3. Cuando el agente propone una modificación de archivo, aparecerá una comparación en línea:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertir el cambio y permitir que el agente haga otra pasada.
4. También puedes abrir el indicador **Files changed** en la parte superior del chat para ver el conjunto completo de archivos que el agente ha modificado durante esta sesión.

> [!NOTE]
> Si una llamada a herramientas solicita permiso (por ejemplo, para ejecutar un comando de terminal), el agente se detendrá y mostrará un cuadro **Allow**. Aprueba únicamente los comandos que te resulte seguro ejecutar.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Dirige al agente para añadir el modo claro

Ahora que el modo de alto contraste está implementado, ampliarás la misma conversación para añadir un selector de modo claro. Como continuas en la misma sesión de chat, el agente conservará todo el contexto de su trabajo anterior, incluidos los componentes que modificó, el enfoque de estilos utilizado y el patrón de almacenamiento local establecido.

1. En el campo de entrada de Copilot Chat, envía la siguiente solicitud de seguimiento:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. El agente continuará desde el punto en el que lo dejó, explorará los cambios que ya había realizado y propondrá incorporaciones para el modo claro.
3. Revisa cada modificación nueva cuando aparezca, igual que hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** en cada comparación.
4. Si el agente sigue una dirección que no deseas, por ejemplo, intenta refactorizar la interfaz de los selectores de una manera que no te convenza, puedes detenerlo con el botón **Stop** situado junto al campo de chat y enviar después un mensaje aclaratorio.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Utiliza solicitudes de seguimiento para pedir ajustes («simplifica el CSS: usa variables CSS en lugar de duplicar selectores»), corregir el rumbo («no añadas un tercer selector; integra el modo claro en el panel de configuración existente») o ampliar el alcance («añade también métodos abreviados de teclado para ambos selectores»).

## Revisa el conjunto de cambios

Antes de confirmar el trabajo, revisa rápidamente todo lo que ha tocado el agente.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver actualizaciones en componentes de Astro, estilos y cualquier prueba relacionada.
3. Abre algunos archivos modificados y recorre las diferencias. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara y confirma los cambios desde el panel Source Control. Los publicarás en la [siguiente lección][next-lesson].

## Resumen y próximos pasos

Has utilizado el modo agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada modificación de archivo a medida que aparecía, has aceptado o rechazado cambios y has enviado solicitudes de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real;
- cómo aceptar o rechazar modificaciones individuales de archivos;
- cómo dirigir una sesión a mitad de camino mediante solicitudes de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado local a lo largo de este taller.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Utilizar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
