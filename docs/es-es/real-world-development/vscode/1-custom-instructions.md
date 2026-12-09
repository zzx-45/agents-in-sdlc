---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Modo agente →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada o Copilot necesita información de contexto, conviene garantizar que ese contexto esté disponible. Una de las formas clave de compartir contexto específico con Copilot son los [archivos de instrucciones][instruction-files], que permiten proporcionar orientaciones sobre la generación de código.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito de ruta;
- generarás el primer fragmento de datos para el filtrado, un ayudante de editores, con las instrucciones *actuales*;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`;
- volverás a ejecutar la misma solicitud y observarás cómo el código generado adopta el nuevo estándar;
- confirmarás la actualización de instrucciones y el fragmento de filtrado en `main` para que Copilot pueda utilizar la orientación actualizada en el siguiente ejercicio.

> [!CAUTION]
> El código generado puede apartarse de algunos estándares establecidos. Copilot no es determinista. El objetivo de este ejercicio es observar la *tendencia* del cambio de comportamiento después de actualizar las instrucciones, no reproducir la salida carácter por carácter.

## Archivos de instrucciones

### Escenario

Como cualquier buen equipo de desarrollo, Tailspin Toys tiene un conjunto de directrices y requisitos para sus prácticas de desarrollo. Entre ellos:

- La capa de datos siempre debe tener pruebas unitarias.
- La interfaz de usuario debe estar en modo oscuro y tener una apariencia moderna.
- Debe añadirse documentación al código en forma de comentarios TSDoc.
- Debe añadirse al inicio de cada archivo un bloque de comentarios que describa qué hace el archivo.

Mediante los archivos de instrucciones te asegurarás de que Copilot dispone de la información adecuada para realizar las tareas conforme a las prácticas destacadas.

### Instrucciones personalizadas

Las instrucciones personalizadas permiten proporcionar contexto y preferencias a Copilot para que comprenda mejor tu estilo de programación y tus requisitos. Esta potente función puede ayudarte a orientar a Copilot y obtener sugerencias y fragmentos de código más relevantes. Puedes especificar convenciones de programación preferidas, bibliotecas e incluso los tipos de comentarios que te gustaría incluir en el código. Puedes crear instrucciones para todo el repositorio o para tipos de archivos específicos y el contexto de una tarea.

Hay dos tipos de archivos de instrucciones:

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **toda** solicitud relativa al repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes. Puede incluir la tecnología utilizada, una descripción de lo que se está creando, las buenas prácticas y otras orientaciones globales.
- Los archivos `.github/instructions/*.instructions.md` pueden crearse para tareas o tipos de archivo concretos. Puedes utilizarlos para ofrecer directrices sobre determinados lenguajes, como TypeScript o Astro, o sobre tareas como crear un componente de interfaz de usuario o un conjunto nuevo de pruebas unitarias.

> [!NOTE]
> Cuando trabajas en tu IDE, los archivos de instrucciones solo se utilizan para generar código en Copilot Chat; no se usan en las finalizaciones de código ni en las sugerencias de siguiente edición.
>
> Copilot Chat, Copilot CLI y el agente de GitHub Copilot en la nube utilizan tanto los archivos a nivel de repositorio como los archivos `*.instructions.md` (con frontmatter `applyTo`) al generar código.
>
> Por último, Copilot [permite utilizar archivos de instrucciones basados en otros estándares][custom-instructions-support], incluidos `AGENTS.md` y `CLAUDE.md`.

### Buenas prácticas para gestionar archivos de instrucciones

Una explicación completa de cómo crear archivos de instrucciones excede el alcance de este taller. Sin embargo, los ejemplos incluidos en el proyecto de ejemplo muestran un enfoque representativo. En términos generales:

- Mantén las instrucciones de `copilot-instructions.md` centradas en la orientación a nivel de proyecto, como una descripción de lo que se está creando, la estructura del proyecto y los estándares globales de programación.
- Utiliza los archivos `*.instructions.md` para proporcionar instrucciones específicas a tipos de archivo (pruebas unitarias, componentes de Astro, la capa de datos) o a tareas concretas.
- Utiliza lenguaje natural. Mantén las directrices claras y proporciona ejemplos de cómo debe o no debe verse el código.

No existe una única forma correcta de crear archivos de instrucciones, igual que no existe una única forma correcta de utilizar la IA. Mediante la experimentación encontrarás qué funciona mejor en tu proyecto.

> [!TIP]
> Todo proyecto que utilice GitHub Copilot debería contar con una colección sólida de archivos de instrucciones. Al explorar los archivos de este proyecto, puedes encontrar archivos para numerosos tipos de tareas, incluidas [actualizaciones de la interfaz de usuario][ui-instructions] y [Astro][astro-instructions].
>
> Copilot también puede ayudarte a generar archivos de instrucciones. Cada entorno lo presenta de forma diferente (por ejemplo, **Configure Chat → Generate Agent Instructions** en VS Code o `/init` en Copilot CLI); el taller correspondiente lo indicará cuando resulte relevante.
>
> ¿Buscas plantillas o un punto de partida? Explora [awesome-copilot][awesome-copilot], un repositorio lleno de archivos de instrucciones, agentes personalizados y otros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explora los archivos de instrucciones personalizadas de este proyecto

Dedica un momento a leer los archivos de instrucciones que incluye este repositorio: hay un archivo principal `copilot-instructions.md` y una colección de archivos `*.instructions.md` para diversas tareas. Ábrelos en el editor o en la interfaz web de GitHub.

1. Abre `.github/copilot-instructions.md`.
2. Explora el archivo y observa la breve descripción del proyecto, además de secciones como **Agent notes**, **Code standards**, **Scripts** y **Repository Structure**. En **Code standards**, observa la orientación anidada sobre los **GitHub Actions Workflows**. Se aplica a cualquier interacción que tengas con Copilot.
3. Abre la carpeta `.github/instructions` y explora su contenido. Encontrarás instrucciones para archivos de Astro, la capa de datos de Drizzle, pruebas y otros elementos.
4. Abre `.github/instructions/unit-tests.instructions.md`. Observa el campo `applyTo` en la parte superior: establece un patrón global, relativo a la raíz del repositorio, que determina a qué archivos se aplican las instrucciones. Aquí, cualquier archivo de prueba de TypeScript (por ejemplo, uno que coincida con `**/*.test.ts`) cumplirá el patrón.
5. Observa las instrucciones específicas para crear pruebas unitarias en este proyecto.
6. Por último, abre `.github/instructions/drizzle.instructions.md` y desplázate hasta el final. Observa los enlaces a otros archivos de instrucciones (como `unit-tests.instructions.md`) y a archivos existentes del proyecto. Así puedes dividir conjuntos grandes de instrucciones en partes reutilizables y orientar a Copilot hacia ejemplos que debe seguir al generar código. Las rutas son relativas al archivo de instrucciones, no a la raíz del repositorio.

> [!NOTE]
> La sección **Code formatting requirements** de `copilot-instructions.md` documenta los estándares de programación del proyecto, pero todavía no exige documentación dentro del código. En los próximos pasos añadirás reglas para los comentarios TSDoc y los encabezados de comentario de archivo.

## Crea una rama para los cambios

Sigamos aquí algunas buenas prácticas y creemos una rama para los cambios.

1. Vuelve al codespace del ejercicio anterior.
2. Abre un terminal nuevo pulsando <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions
   ```

## Utiliza Copilot Chat *antes* de actualizar las instrucciones

> [!TIP]
> **Abre Copilot Chat**
>
> Antes de empezar los ejercicios siguientes, vuelve a tu codespace, abre el panel de Copilot Chat y selecciona **New Chat** para iniciar una conversación limpia. Los modos y modelos varían en cada ejercicio; cada paso los indica donde corresponda.

Para comprobar el efecto de las instrucciones personalizadas, empieza enviando una solicitud con el archivo de instrucciones actual. Después lo actualizarás y volverás a enviar la misma solicitud para ver la diferencia.

1. Cierra las pestañas del editor abiertas desde ejercicios anteriores para que Copilot solo considere el contexto que quieres.
2. Abre `src/lib/publishers.ts` para que Copilot sepa dónde debe vivir el ayudante.
3. Selecciona **Agent** en el menú desplegable de agentes de la vista de Chat para que Copilot pueda aplicar cambios en los archivos.

   ![Captura que muestra el selector de agentes en la vista de Chat](../../../_images/shared-chat-mode-selector.png)

4. Envía la siguiente solicitud:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot explora el proyecto y aplica las actualizaciones de código; suele modificar el archivo del ayudante y sus pruebas.
6. Observa que el ayudante propuesto es una función tipada que recibe un cliente `db` como primer argumento y devuelve una matriz tipada de editores. Esto procede de las convenciones de capa de datos de `.github/instructions/drizzle.instructions.md`, que se aplica a `src/lib/*.ts`.
7. Observa que el código propuesto **no incluye** comentarios TSDoc ni un encabezado de comentario a nivel de archivo.

> [!CAUTION]
> Como Copilot no es determinista, existe la posibilidad de que añada comentarios incluso sin indicárselo. Si ocurre, no pasa nada: el objetivo sigue siendo comprobar la mejora de coherencia después de actualizar las instrucciones.

## Añade un nuevo estándar al repositorio

Como hemos señalado anteriormente, `.github/copilot-instructions.md` está diseñado para proporcionar información del proyecto a Copilot. Vamos a asegurar que los estándares de programación del repositorio estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting requirements**, que debería estar cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero no contiene todavía una regla para documentación dentro del código, razón por la que el ayudante generado no incluía comentarios.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de comentario de archivo y comentarios TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para directrices globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretas. El archivo del repositorio es el lugar adecuado para estándares globales como la regla de comentarios que acabas de añadir.

## Vuelve a ejecutar la solicitud y observa el cambio

1. Vuelve a Copilot Chat y selecciona **New Chat** para limpiar el contexto.
2. Haz clic de nuevo en `src/lib/publishers.ts` para que Copilot se centre en el archivo correcto.
3. Envía la **misma solicitud** que antes:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observa que el archivo propuesto ahora empieza con un bloque de comentarios parecido a:

   ```typescript
   /**
    * Ayudantes de acceso a datos de editores para la plataforma Tailspin Toys Crowd Funding.
    * Proporciona funciones para recuperar información de editores desde la base de datos.
    */
   ```

5. Observa que la función propuesta ahora incluye un comentario TSDoc parecido a:

   ```typescript
   /**
    * Devuelve una lista de todos los editores con su id y nombre.
    *
    * @param db - El cliente de base de datos Drizzle.
    * @returns Una promesa que se resuelve en una matriz de objetos de editor.
    */
   ```

Acabas de orientar a Copilot para que siga un nuevo estándar del proyecto y lo aplique a código real que la siguiente actividad utilizará.

## Confirma las instrucciones y envía la rama

Los archivos de instrucciones son como cualquier otro recurso del repositorio: se gestionan con el mismo enfoque de control de código fuente que cualquier otro elemento. Así que vamos a confirmar y enviar la rama a nuestro repositorio.

1. Abre una ventana nueva del terminal pulsando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
2. Desde el terminal, confirma que están presentes los cambios de instrucciones y del ayudante ejecutando:

   ```bash
   git status
   ```

3. Desde el terminal, prepara y confirma la actualización de instrucciones y todos los archivos que Copilot haya modificado para establecer la base del ayudante:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Si git status muestra otras actualizaciones de compatibilidad (por ejemplo, pruebas), añade también esos archivos.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Desde el terminal, envía la rama al repositorio:

   ```bash
   git push -u origin custom-instructions
   ```

## Crea y combina una solicitud de incorporación de cambios

Una vez enviada la rama, debes crear una solicitud de incorporación de cambios y vincularla a la incidencia del estándar de documentación en tu backlog. Podríamos hacerlo manualmente, pero Copilot puede hacerlo en nuestro nombre mediante las herramientas de GitHub ya conectadas al proyecto. Vamos a pedir a Copilot que encuentre la incidencia, cree la PR para cerrarla y, después, la combine.

> [!NOTE]
> Este es el primer ejercicio en el que Copilot actúa en GitHub por ti. La plantilla del proyecto ya conecta las herramientas de GitHub a tu espacio de trabajo, así que no tienes que configurarlas: la primera vez que Copilot utilice una, VS Code puede pedirte que inicies sesión en GitHub. Sigue las instrucciones y autoriza el acceso.

1. Abre Copilot Chat dentro de tu codespace.
2. Pulsa <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir la vista de Copilot Chat y asegúrate de que está seleccionado **Agent** en el selector de agentes.
3. Pide a Copilot que encuentre la incidencia relacionada con la actualización del archivo de instrucciones y cree una PR desde la rama actual que describa tanto las actualizaciones de instrucciones como la nueva base del ayudante de editores:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot empezará a buscar la incidencia y crear la PR.
5. Cuando se te solicite **Allow** para que Copilot realice acciones de GitHub en tu nombre, revisa el comando y selecciona **Allow** según corresponda.
6. Cuando se haya creado la PR, pide a Copilot que la combine y vuelva a devolver la rama a `main` con la siguiente solicitud:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Cuando se te solicite **Allow** para que Copilot realice acciones de GitHub y ejecute comandos de shell en tu nombre, revisa la operación y selecciona **Allow** según corresponda.

Ya has creado y combinado una solicitud de incorporación de cambios con ayuda de GitHub Copilot.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones en este proyecto y, después, has utilizado Copilot Chat en VS Code para:

- enviar una solicitud de generación de código y observar qué produce Copilot con las instrucciones *existentes*;
- añadir un nuevo estándar global a `.github/copilot-instructions.md`;
- volver a ejecutar la misma solicitud y observar cómo el código propuesto adopta el nuevo estándar;
- confirmar la actualización de instrucciones y la base del ayudante en `main` para que el siguiente ejercicio pueda continuar desde ellas.

A continuación, pondrás esas instrucciones en práctica en el [modo agente][next-lesson], mientras Copilot añade una nueva característica al código.

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas de Copilot][copilot-instructions-five-tips]
- [Instrucciones personalizadas personales para GitHub Copilot][personal-instructions]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
