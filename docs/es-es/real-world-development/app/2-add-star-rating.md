---
title: "Lección 2 - Añade valoraciones con estrellas: una mejora rápida"
description: "Inicia tu primera sesión de agente en la aplicación GitHub Copilot, haz un cambio pequeño en las tarjetas de juegos y combínalo en tu primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Ya has explorado el espacio de trabajo y probado un chat rápido. Ahora iniciarás una **sesión de agente** y harás tu primer cambio en el proyecto. Será pequeño: los datos de los juegos ya incluyen una valoración con estrellas, pero las tarjetas de la página de inicio no la muestran. Pedirás al agente que la muestre, revisarás el cambio y lo combinarás en tu primera solicitud de incorporación de cambios.

En esta lección:

- iniciarás una sesión de agente y conocerás su estructura;
- pedirás al agente que haga un cambio pequeño y concreto en el proyecto;
- revisarás el cambio en la vista de diferencias del espacio de trabajo;
- ejecutarás la aplicación en local y comprobarás el cambio en el navegador;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas, que ya aparece en la página de detalles. Sin embargo, las tarjetas de la página de inicio solo muestran el título, la categoría, el editor y la descripción. Para empezar, le pedirás al agente que muestre en cada tarjeta la valoración existente. Es un cambio pequeño y autónomo, ideal para tu primera sesión.

## Partes de una sesión

Una **sesión** es una conversación con un agente que se ejecuta en su propio espacio de trabajo aislado. Cada sesión obtiene un **árbol de trabajo y una rama de Git propios**, lo que permite ejecutar varias sesiones a la vez —una para añadir una función y otra para corregir un error, por ejemplo— sin que interfieran entre sí. Las sesiones aparecen en la barra lateral, agrupadas por repositorio; selecciona una para cambiar a ella.

En una sesión verás tres elementos: la **conversación** con el agente, la **actividad de las herramientas** mientras explora y edita archivos, y la lista de **archivos modificados** con sus diferencias.

## Inicia una sesión y solicita el cambio

Vamos a iniciar una sesión nueva para explorar el proyecto e implementar la función. Durante la [configuración de la aplicación][prior-lesson], añadiste el proyecto desde su repositorio de GitHub. Crearemos una sesión para ese repositorio y solicitaremos el cambio.

1. Vuelve a abrir la aplicación GitHub Copilot.
2. Selecciona **+** en la parte superior de la barra lateral para iniciar una sesión.
3. Selecciona `tailspin-toys` como repositorio.
4. Elige un **new working tree** y el modo **Interactive** debajo del campo del prompt. Después, solicita el cambio:

    ```plaintext
    Muestra la valoración starRating sobre 5 en cada tarjeta de juego de la página de lista. Si la valoración es null, muestra "No rating yet". Mantén el diseño de las tarjetas, añade pruebas y ejecuta las comprobaciones pertinentes.
    ```

5. Pulsa <kbd>Enter</kbd> para enviar el prompt a Copilot.

La aplicación Copilot empezará creando un árbol de trabajo nuevo, una copia aislada del proyecto. Después, explorará el proyecto, localizará los archivos que debe actualizar para añadir la función y creará el código necesario. ¡Ya has añadido una función con la aplicación Copilot!

## Revisa las diferencias

Antes de combinar cualquier cambio generado por IA, por pequeño que sea, hay que revisarlo. Vamos a examinar los cambios directamente en la aplicación Copilot.

1. En la esquina superior derecha de la aplicación, selecciona **Toggle review panel**. En el panel que aparece, selecciona **Changes** para ver los archivos modificados y sus diferencias.

    ![Barra de herramientas superior de la aplicación GitHub Copilot con una flecha que señala el botón Toggle review panel, a la derecha de Create PR](../../../_images/app-2-review-panel.png)

2. Deberías ver que se ha añadido código a `GameCard.astro`, el archivo principal utilizado para mostrar los detalles de un juego. Debería parecerse a este fragmento: muestra la valoración si existe y, si `starRating` tiene el valor `null`, devuelve el texto alternativo `"No rating yet"`:

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> Como Copilot, al igual que todas las herramientas de IA generativa, es probabilístico y no determinista, el código exacto puede variar. Sin embargo, debería ser parecido.

## Comprueba los cambios

Antes de abrir el navegador, revisa los resultados de las comprobaciones automáticas del agente. Confirma que las pruebas cubren una valoración numérica de `starRating` y el caso alternativo `null`. Si falta un requisito previo o se ha omitido una comprobación, no la des por superada; revisa cualquier solicitud de instalación antes de aprobarla.

No basta con leer el código y dar por sentado que funciona. Pídele a Copilot que abra el sitio para que puedas examinar la interfaz actualizada. Le pedirás que inicie el sitio web y lo abrirás en un canvas de navegador.

> [!TIP]
> Un canvas es un widget interactivo disponible dentro de la aplicación Copilot. Más adelante explorarás canvases personalizados e incluso crearás uno, pero ahora utilizaremos el canvas de navegador integrado.

1. Pídele a Copilot que inicie la aplicación y abra la página en el canvas de navegador:

    ```plaintext
    Inicia la aplicación y ábrela en el canvas de navegador.
    ```

2. Al cabo de unos instantes, se iniciará la aplicación y aparecerá una ventana del navegador dentro de la aplicación Copilot.
3. Comprueba que las tarjetas de juegos valorados muestren su puntuación sobre cinco.
4. Cuando termines, pídele a Copilot que detenga el servidor de desarrollo que ha iniciado para esta sesión y cierre el canvas de navegador:

    ```plaintext
    Detén el servidor de desarrollo y cierra el canvas de navegador.
    ```

## Abre y combina tu primera solicitud de incorporación de cambios

Ya has creado la función. Ahora abre una solicitud de incorporación de cambios (PR) para combinar el código nuevo con el código base existente.

1. Selecciona **Create PR** en la esquina superior derecha.
2. Si se te solicita, selecciona **Sign in with your browser** y sigue las instrucciones para autenticarte.
3. Si Copilot indica que la política del repositorio exige vincular una incidencia antes de crear la solicitud, confirma que debe seguir ese proceso.
4. Copilot empezará a crear la solicitud.
5. Selecciona el globo **PR** situado justo encima del chat para abrir la solicitud en el panel de revisión. Allí podrás revisarla.
6. Cuando estés listo, selecciona **Ready to merge**.
7. En el cuadro de diálogo nuevo, selecciona **Merge pull request** para combinar la solicitud.

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con la aplicación GitHub Copilot. En concreto:

- has iniciado una sesión de agente y has aprendido cómo se estructuran las sesiones;
- has pedido al agente que hiciera un cambio pequeño y concreto en las tarjetas de juegos;
- has revisado el cambio en la vista de diferencias del espacio de trabajo;
- has ejecutado la aplicación en local y comprobado la valoración con estrellas en el navegador;
- has abierto la solicitud 1, revisado sus comprobaciones y la has combinado explícitamente.

A continuación, [partirás de la incidencia de filtrado y utilizarás los modos Plan y Autopilot][next-lesson] para crear una función más amplia.

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#instala-y-configura-la-aplicacion-github-copilot
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
