---
title: "Ejercicio 0: Requisitos previos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de empezar los ejercicios de VS Code, necesitas preparar todo. Crearás tu propia copia del repositorio Tailspin Toys, pondrás en marcha un [codespace][codespaces] desde el que trabajar y comprobarás que GitHub Copilot Chat esté activo en el editor.

## Configura el repositorio del taller

Para crear una copia del repositorio con el código que vas a desarrollar, utiliza la [plantilla][template-repository]. La nueva instancia contendrá todos los archivos necesarios para el taller y la utilizarás a lo largo de los ejercicios.

1. En una ventana nueva del navegador, navega a la [plantilla de Tailspin Toys][tailspin-template].
2. Crea tu propia copia del repositorio seleccionando el botón **Use this template** en la página del repositorio del taller. Después, selecciona **Create a new repository**.

    ![Botón Use this template](../../../_images/ex0-use-template.png)

3. Si haces el taller como parte de un evento dirigido por GitHub o Microsoft, sigue las instrucciones de los mentores. En caso contrario, puedes crear el repositorio en una organización en la que tengas acceso a GitHub Copilot.

    ![Configuración del repositorio creado a partir de la plantilla](../../../_images/ex0-repository-settings.png)

4. Anota la ruta del repositorio creado (**nombre-de-organizacion-o-usuario/nombre-del-repositorio**), porque tendrás que consultarla más adelante en el taller.

> [!NOTE]
> **Tu backlog está listo**
>
> Cuando creas el repositorio a partir de la plantilla, se genera automáticamente el backlog de incidencias de GitHub. Trabajarás con estas incidencias a lo largo del taller; no tienes que crear ninguna tú.

## Crea un codespace

Ahora utilizarás un codespace para completar los ejercicios del taller.

[GitHub Codespaces][codespaces] es un entorno de desarrollo basado en la nube que permite escribir, ejecutar y depurar código directamente desde el navegador. Incluye un IDE completo con compatibilidad con varios lenguajes de programación, extensiones y herramientas.

1. Navega a tu repositorio recién creado.
2. Selecciona el botón verde **Code**.

    ![Botón Code](../../../_images/ex0-code-button.png)

3. Selecciona la pestaña **Codespaces** y pulsa el botón **+** para crear un Codespace.

    ![Creación de un Codespace](../../../_images/ex0-create-codespace.png)

La creación del codespace tarda varios minutos, aunque es mucho más rápida que instalar manualmente todos los servicios. Puedes aprovechar este tiempo para explorar otras funciones de GitHub Copilot, a las que volveremos después.

> [!CAUTION]
> Volverás al codespace en un ejercicio posterior. Por ahora, déjalo abierto en una pestaña del navegador.

> [!NOTE]
> Este taller está pensado para ejecutarse dentro de un codespace o de un [contenedor de desarrollo local][dev-containers]. Ambos garantizan que el entorno dispone de los requisitos previos necesarios para una experiencia fluida. Si prefieres ejecutarlo localmente, abre el repositorio clonado en VS Code y selecciona **Reopen in Container** cuando se te solicite. VS Code creará el mismo contenedor de desarrollo que utiliza el codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## Utiliza Copilot Chat y el modo agente

Para acceder al modo agente de GitHub Copilot Chat, necesitas tener instalada la extensión GitHub Copilot Chat en tu IDE. Debería estarlo ya si utilizas un GitHub Codespace.

> [!TIP]
> Si no tienes instalada la extensión GitHub Copilot Chat, puedes [instalarla desde Visual Studio Code Marketplace][copilot-chat-extension]. También puedes abrir la vista Extensiones de Visual Studio Code, buscar **GitHub Copilot Chat** y seleccionar **Install**.

Una vez instalada la extensión, puede que tengas que autenticarte con tu cuenta de GitHub para habilitarla.

1. Vuelve a tu codespace.
2. Si no ves Copilot Chat a la derecha del editor, selecciona el icono de **Copilot Chat** en la parte superior del codespace.
3. Escribe un mensaje como «Hola, mundo» en la ventana de Copilot Chat y pulsa Enter. Esto debería activar Copilot Chat.
4. Si no has iniciado sesión, se te pedirá que lo hagas con tu cuenta de GitHub. Sigue las instrucciones para autenticarte.

    ![Ejemplo del cuadro de autenticación de Copilot Chat](../../../_images/ex1-copilot-authentication.png)

5. Después de autenticarte, debería aparecer la ventana de Copilot Chat.

## Resumen

¡Enhorabuena! Has creado una copia del repositorio del taller y también has comenzado el proceso de creación de tu codespace, que utilizarás cuando empieces a escribir código.

## Próximo paso

Vamos a empezar a poner Copilot a trabajar. Continúa con el [Ejercicio 1 - Instrucciones personalizadas][next-lesson], donde aprenderás a indicar a Copilot las convenciones de tu proyecto.

## Recursos

- [Resumen de GitHub Codespaces][codespaces]
- [Crear un repositorio a partir de una plantilla][template-repository]
- [Primeros pasos con Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
