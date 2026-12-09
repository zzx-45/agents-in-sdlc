---
title: "Ejercicio 1 - Instrucciones personalizadas (Agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Requisitos previos][previous-lesson] · [Siguiente lección: Agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con IA generativa. Si una tarea debe realizarse de una manera determinada o Copilot necesita cierta información de contexto, conviene garantizar que esa información esté disponible. Los [archivos de instrucciones][instruction-files] permiten proporcionar esa orientación para que Copilot comprenda no solo *qué* quieres que haga, sino *cómo* quieres que lo haga.

En este ejercicio:

- explorarás cómo el contexto específico del proyecto, las directrices de programación y los estándares de documentación llegan a Copilot a través de las instrucciones personalizadas del repositorio y los archivos de instrucciones con ámbito de ruta;
- añadirás un nuevo estándar para todo el repositorio a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los recorridos de VS Code y CLI, aquí no ejecutarás una comparación *antes/después*. El agente de GitHub Copilot en la nube trabaja de forma asíncrona en incidencias de GitHub, por lo que el efecto es más difícil de demostrar en tiempo real. Verás la influencia del archivo de instrucciones más adelante en este recorrido, cuando revises las solicitudes de incorporación de cambios que genere el agente en la nube.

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

- `.github/copilot-instructions.md`, un único archivo de instrucciones enviado a Copilot en **toda** solicitud relacionada con el repositorio. Debe contener información del proyecto relevante para la mayoría de las solicitudes de chat o CLI enviadas a Copilot. Puede incluir la tecnología utilizada, una descripción de lo que se está creando, las buenas prácticas y otras orientaciones globales.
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

## Añade un nuevo estándar al repositorio

El siguiente paso es la única edición que realizarás aquí: añadir una regla global que exija que la documentación viva en el código mediante comentarios TSDoc y un encabezado de comentario a nivel de archivo. El agente en la nube recogerá esta información cuando trabaje en las incidencias que le asignes más adelante en este recorrido.

Antes de editar, prepara una rama en la que trabajar. El agente en la nube leerá tus instrucciones desde la rama a la que se dirige la incidencia, pero aun así confirmarás los cambios de forma limpia:

1. Desde el terminal del codespace, crea y activa una rama nueva:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como hemos señalado antes, `.github/copilot-instructions.md` está pensado para proporcionar información del proyecto a Copilot. Vamos a asegurarnos de que los estándares de programación del repositorio estén documentados para mejorar las sugerencias de código.

1. Vuelve a abrir `.github/copilot-instructions.md`.
2. Busca la sección **Code formatting requirements**, que debería estar cerca de la línea 27. Observa cómo documenta los estándares de programación del proyecto, pero no contiene aún una regla para documentación dentro del código, razón por la que el ayudante generado no incluía comentarios.
3. Añade las siguientes líneas de Markdown justo debajo de los estándares existentes para indicar a Copilot que añada encabezados de archivo y comentarios TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Guarda `copilot-instructions.md`.

> [!TIP]
> Como viste en la lección anterior, los archivos de instrucciones pueden crearse a nivel de repositorio (`.github/copilot-instructions.md`) para directrices globales o como archivos `*.instructions.md` para lenguajes, tipos de archivo o tareas concretos. El archivo de repositorio es el lugar adecuado para estándares globales como la regla de comentarios que acabas de añadir.

## Confirma, envía y combina la actualización de instrucciones

El agente en la nube lee los archivos de instrucciones desde la rama a la que se dirige la incidencia. Cuando asignes una incidencia a Copilot en el siguiente ejercicio, Copilot creará una rama desde `main`, así que tus cambios de instrucciones deberán llegar a `main` para que los recoja.

1. Prepara y confirma los cambios:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envía la rama:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abre una solicitud de incorporación de cambios desde `custom-instructions-cloud` hacia `main` en github.com y combínala. El agente en la nube leerá estas instrucciones al trabajar en las incidencias asignadas en el siguiente ejercicio.

> [!TIP]
> Si prefieres trabajar directamente en `main` en este taller, puedes omitir la rama y confirmar los cambios directamente en `main`. El paso de crear una rama sirve para reflejar cómo se haría en un proyecto real.

## Resumen y próximos pasos

Has explorado cómo Copilot obtiene contexto de los archivos de instrucciones en este proyecto y has añadido un nuevo estándar global a `.github/copilot-instructions.md`. Verás ese estándar aplicado en las solicitudes de incorporación de cambios que genere el agente en la nube durante el resto de este recorrido.

A continuación, [asignarás tu primera incidencia al agente de GitHub Copilot en la nube][next-lesson].

## Recursos

- [Archivos de instrucciones para personalizar GitHub Copilot][instruction-files]
- [Buenas prácticas para crear instrucciones personalizadas][instructions-best-practices]
- [5 consejos para escribir mejores instrucciones personalizadas de Copilot][copilot-instructions-five-tips]
- [Awesome Copilot: una colección de archivos de instrucciones y otros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
