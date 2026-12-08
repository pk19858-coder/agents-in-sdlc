---
title: "Lección 1 - Instala la aplicación GitHub Copilot"
description: "Instala la aplicación GitHub Copilot, conecta el repositorio que has creado a partir de la plantilla, familiarízate con el espacio de trabajo y prueba un chat rápido."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot][about-copilot-app]** es una aplicación de escritorio para desarrollar con agentes. Está basada en GitHub Copilot CLI y se integra de forma nativa con GitHub, por lo que los repositorios, ramas y procesos de CI funcionan sin configuración adicional. Está pensada para flujos de trabajo en los que diriges varios agentes en paralelo —cada uno en su propio espacio de trabajo aislado— en lugar de hacer todo el trabajo tú, y automatizas tareas repetitivas. Ya tienes Node.js instalado y una copia del proyecto preparada. Ahora instalarás la aplicación y conectarás ese repositorio.

En esta lección:

- instalarás la aplicación GitHub Copilot e iniciarás sesión;
- añadirás el proyecto a la aplicación desde su repositorio de GitHub;
- te familiarizarás con el espacio de trabajo y el backlog que se ha generado a partir de la plantilla;
- probarás un chat rápido para conocer mejor la aplicación.

## Escenario

Tu equipo está empezando a utilizar agentes de IA para resolver un backlog cada vez mayor. La aplicación Copilot proporciona un lugar central para dirigir ese trabajo: seleccionar incidencias, ejecutar agentes, revisar cambios y combinar solicitudes. En esta lección instalarás y conectarás la aplicación y aprenderás a iniciar una conversación sobre el proyecto.

> [!NOTE]
> Necesitas un plan de Copilot válido: Copilot Free, Copilot Student o cualquier plan de pago (Pro, Pro+, Business o Enterprise). Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**.

## Instala y configura la aplicación GitHub Copilot

Para utilizar la aplicación GitHub Copilot, primero hay que instalarla. Hay versiones para Windows, macOS y Linux. Vamos a instalar la aplicación, autenticarnos y añadir el repositorio de Tailspin Toys.

1. En un navegador, abre la [página de la aplicación GitHub Copilot][download-app].
2. Descarga la aplicación para tu plataforma e instálala siguiendo las instrucciones de la página.
3. Abre la aplicación.
4. Selecciona **Sign in to GitHub** y sigue las instrucciones para iniciar sesión con una cuenta de GitHub.com o GHE.com. Si utilizas GitHub Enterprise Cloud con residencia de datos, selecciona **GitHub Enterprise Cloud** y escribe el nombre de host `*.ghe.com` cuando se te solicite.

   Si utilizas GitHub Enterprise Server, primero completa la incorporación con tu cuenta en la nube. Después, abre **Settings**, selecciona **Accounts**, selecciona **Add account** y elige **GitHub Enterprise Server**. Sigue las instrucciones para autorizar la aplicación en el navegador, tal como se describe en la [guía de inicio de sesión de Enterprise Server][ghes-sign-in].

5. Si durante la incorporación se te ofrece seleccionar un repositorio, selecciona el repositorio Tailspin Toys que has creado a partir de la plantilla. También puedes omitir la selección y añadir el proyecto más adelante.
6. Cuando se te solicite, elige un tema y termina la incorporación.
7. Busca el repositorio en **Sessions**, en la barra lateral. Si ya aparece en la lista, no hace falta volver a añadirlo.
8. Si todavía no está conectado, selecciona **+** junto a **Sessions** para crear una sesión y, después, selecciona **Add GitHub repository**. Utiliza el propietario y el nombre del repositorio que anotaste en la lección de requisitos previos.
9. Comprueba que el repositorio aparezca en la barra lateral. En la disposición que utilizamos, las carpetas de los repositorios, como `tailspin-toys`, aparecen agrupadas en **Sessions** y las sesiones individuales, debajo de cada repositorio.

## Familiarízate con el espacio de trabajo

Con el proyecto conectado, dedica un momento a explorar la aplicación. La barra lateral organiza el trabajo en varias áreas:

- **New**: inicia aquí una sesión de chat nueva con Copilot.
- **Pull requests**: consulta las solicitudes de incorporación de cambios mediante la integración nativa con GitHub. Puedes explorar y filtrar las solicitudes, comprobar el estado de CI y revisarlas sin salir de la aplicación.
- **Issues**: consulta las incidencias de la misma manera. Puedes explorarlas, filtrarlas e iniciar una sesión a partir de una incidencia.
- **Automations**: tareas guardadas de agentes que se ejecutan según un calendario o cuando las inicias. Son útiles para gestionar listas de tareas, el mantenimiento periódico del proyecto u otras tareas rutinarias. El resumen las propone como siguiente paso, no como otro ejercicio del taller.
- **Customize**: añade funciones a la aplicación Copilot mediante servidores MCP, complementos, habilidades y otros componentes. La utilizarás para configurar Playwright MCP.
- **Chats**: conversaciones ligeras para preguntas e ideas que no necesitan una rama ni un espacio de trabajo propio. Esta sección aparece después de iniciar el primer chat. Si no está visible, selecciona **+** junto a **Sessions** para iniciar un chat.
- **Sessions**: agrupa las carpetas de los repositorios y las sesiones de agente. Selecciona el nombre de un repositorio, como `tailspin-toys`, para abrir la vista del repositorio, o selecciona una sesión debajo para volver a la conversación. Cada sesión se ejecuta en su propio espacio de trabajo aislado, así que puedes ejecutar varias a la vez sin que interfieran entre sí. Iniciarás la primera sesión cuando añadas las valoraciones con estrellas.

¡Explorarás el espacio de trabajo mientras avanzas por el taller!

> [!TIP]
> Si tienes dudas, pregúntale a Copilot. Si no sabes cómo hacer algo o si es posible, Copilot puede orientarte.

### Encuentra el backlog inicial

Es probable que casi todos los proyectos tengan un backlog; Tailspin Toys también. Vamos a explorar el backlog que se creó al utilizar la plantilla.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio Tailspin Toys, no una sesión individual. Después, selecciona **Issues** en la navegación superior del repositorio.
2. Busca estas incidencias por su título; no des por sentado que tendrán números concretos:

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Selecciona una incidencia para leer los detalles. Cada incidencia también permite iniciar una sesión de agente. Partirás de la incidencia de filtrado después de hacer un primer cambio breve.

> [!NOTE]
> Las listas de **Issues** y **Pull requests** se filtran automáticamente para mostrar solo los elementos de los repositorios que has añadido a la aplicación Copilot. ¿Quieres ver el trabajo de otros repositorios? Añádelos a la aplicación.

## Prueba un chat rápido

Una buena forma de familiarizarte con la aplicación es utilizarla para aprender sobre la propia aplicación. Para ello, un **chat rápido** es justo lo que necesitas. Puedes hacer una pregunta o proponer ideas sin crear una rama o un árbol de trabajo; es ideal para preguntas rápidas y puntuales, sin iniciar una sesión.

1. En la barra lateral, selecciona **+** junto a **Chats** para abrir un chat nuevo. Si **Chats** todavía no está visible, selecciona **+** junto a **Sessions** para iniciar el primer chat; después aparecerá **Chats**.
2. Pregunta cómo funcionan las sesiones de la aplicación:

   ```plaintext
   ¿Cómo utiliza los árboles de trabajo la aplicación GitHub Copilot?
   ```

3. Lee la respuesta en la vista de conversación. Cada sesión se ejecuta en su propio árbol de trabajo de Git aislado, lo que permite ejecutar varios agentes en paralelo sin que interfieran entre sí. Puedes continuar la conversación o iniciar un chat nuevo cuando quieras.

## Resumen y siguientes pasos

¡Enhorabuena! Has instalado la aplicación GitHub Copilot, conectado el proyecto y explorado el espacio de trabajo. Has aprendido a:

- instalar la aplicación e iniciar sesión en GitHub;
- añadir un proyecto desde su repositorio de GitHub;
- familiarizarte con el espacio de trabajo y buscar el backlog inicial en **Issues**;
- utilizar un chat rápido para hacer una pregunta puntual.

A continuación, [iniciarás tu primera sesión de agente][next-lesson] y le pedirás que muestre una valoración con estrellas en las tarjetas de juegos.

## Recursos

- [Acerca de la aplicación GitHub Copilot][about-copilot-app]
- [Introducción a la aplicación GitHub Copilot][getting-started]
- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
