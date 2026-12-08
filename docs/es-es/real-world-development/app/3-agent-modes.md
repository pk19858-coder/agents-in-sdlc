---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos de agente: utiliza Plan para acordar un enfoque, Autopilot para crear filtros a partir de una incidencia e Interactive para revisar y comprobar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Empezamos añadiendo una función pequeña al proyecto, pero los cambios más amplios necesitan un proceso más completo. La aplicación GitHub Copilot está diseñada para adaptarse al flujo de trabajo de una organización y ayudarnos a desarrollar lo correcto de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una función, comprobarás que el código es válido y que la función se comporta como esperas y, por último, la combinarás correctamente en el proyecto.

> [!NOTE]
> A medida que avances en el flujo de trabajo de esta función, seguirás utilizando la misma sesión. Normalmente se usarían sesiones o solicitudes de incorporación de cambios distintas para diferentes tipos de archivo, pero aquí haremos un atajo para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una sesión de agente a partir de una incidencia de GitHub;
- definirás requisitos en el modo **Plan**;
- implementarás la nueva función en el modo **Autopilot**;
- revisarás el código;
- comprobarás manualmente la función en un canvas de navegador.

A medida que avances, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación MCP, crearás un agente de QA y abrirás la solicitud de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y los visitantes necesitan acotar los juegos por categoría y editor. La incidencia del backlog describe la función, pero antes de programar hay que acordar algunos detalles, como la combinación de categorías. Utilizarás el modo Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Introducir agentes de programación con IA en el flujo de desarrollo no cambia los fundamentos. De hecho, son aún más importantes. La mayoría de los desarrolladores siguen un proceso parecido a este:

1. Abrir una incidencia registrada con los detalles del trabajo.
2. Planificar lo que hay que desarrollar.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Comprobar manualmente la nueva funcionalidad.
6. Crear una solicitud de incorporación de cambios (PR).
7. Combinar el código cuando se haya revisado y se hayan superado las comprobaciones de integración continua.

> [!NOTE]
> Los detalles concretos dependen del equipo y de la organización, pero la mayoría de los procesos son variaciones de este esquema.

Al seguir este enfoque habitual, te aseguras de que el código generado por IA cumpla los requisitos y pase por el mismo proceso de revisión que el código escrito manualmente.

## Modos de sesión

El **modo de sesión** determina cuánta autonomía tiene el agente. Puedes seleccionarlo en el menú desplegable situado debajo del campo del prompt y cambiarlo en cualquier momento:

- **Interactive**: trabajas con el agente. Propone cambios y espera a que le indiques cómo continuar.
- **Plan**: el agente primero crea un plan. Lo revisas y apruebas antes de que el agente lo ejecute.
- **Autopilot**: el agente trabaja de forma totalmente autónoma: escribe código, ejecuta pruebas e itera sin esperar indicaciones.

Empieza en el modo Plan, revisa el plan y, después, utiliza Autopilot para implementarlo.

## Inicia una sesión a partir de la incidencia

Antes de empezar, comprueba que la solicitud de las valoraciones con estrellas se haya combinado y que la rama local `main` esté actualizada.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio Tailspin Toys y, después, selecciona **Issues** en la navegación superior. Abre la incidencia **Allow users to filter games by category and publisher**. Es una incidencia existente incluida en la plantilla; no hace falta crear otra.
2. Selecciona **New session** y crea un **new working tree** a partir de `main` actualizada.

    ![Vista de la incidencia en la aplicación GitHub Copilot con una flecha que señala el botón New session](../../../_images/app-new-session-from-issue.png)

3. Comprueba que la incidencia esté asociada a la sesión y selecciona **Plan** en el selector de modo.

> [!NOTE]
> Si no se encuentra Node.js o npm, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en el terminal, pero no en la sesión, revisa la configuración de `PATH` o del gestor de versiones de la aplicación y ciérrala por completo antes de volver a abrirla. Reintenta la operación y las comprobaciones que hayan fallado. No reinstales npm solo porque el agente no lo encuentre.

## Planifica la función de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has iniciado la sesión desde la incidencia, Copilot ya tiene el contexto de la solicitud. Envía:

```plaintext
Crea esta función.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluya los filtros de categoría y editor, controles accesibles, cambios en la capa de acceso a datos y pruebas. Aclara cualquier comportamiento dudoso, por ejemplo, cómo combinar varias categorías o qué mostrar cuando ningún juego coincida.

El plan debe incluir lint, pruebas unitarias, pruebas E2E y comprobación de tipos con las herramientas existentes del proyecto. Limítalo a implementar y probar los filtros: crearás la solicitud después de completar el flujo de calidad. Pide los cambios necesarios antes de aprobar el plan y conserva a mano la URL de la incidencia y cualquier aclaración acordada para comprobar la función más adelante.

## Aprueba explícitamente Autopilot

Cuando estés conforme con el plan, selecciona **Approve and implement this plan** o la opción equivalente de tu versión. Comprueba qué modo está activo en lugar de suponer que la aprobación ha cambiado el modo. Verifica que el indicador muestre **Autopilot**.

Copilot empezará a implementar la función. Seguirá el plan acordado, generará código y ejecutará pruebas.

> [!NOTE]
> Al aprobar el plan, es posible que la implementación empiece inmediatamente, así que revísalo antes. Si Copilot informa de dependencias ausentes o conflictos de puertos, resuelve primero el problema de configuración antes de dar las comprobaciones por completas. Detén solo los servidores que hayas iniciado tú.

## Revisa y comprueba la implementación

Una vez generado el código, hay que revisarlo antes de combinarlo, como cualquier otro cambio. Revisaremos el código y ejecutaremos el sitio para comprobar que todo funciona.

1. Abre **Changes** y revisa la implementación de los filtros y sus pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de categorías y editores. Comprueba que los cambios sigan las instrucciones existentes del repositorio.
3. Revisa los resultados de lint, las pruebas unitarias y E2E y la comprobación de tipos. Una comprobación omitida no cuenta como superada.
4. Resuelve los errores y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración E2E de Playwright compila y sirve una vista previa, y puede reutilizar un servidor local. Asegúrate de que el servidor probado pertenezca a este árbol de trabajo y no a una lección anterior.

## Prueba la nueva función

El código parece correcto, pero ¿funciona? Vamos a iniciar la aplicación como antes y abrir el sitio en un canvas de navegador.

1. Pídele a Copilot que inicie la aplicación y abra la página en el canvas:

    ```plaintext
    Inicia la aplicación y ábrela en el canvas de navegador.
    ```

2. Al cabo de unos instantes, se iniciará la aplicación y aparecerá una ventana del navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y comprueba que los resultados coincidan. Borra el filtro y, después, selecciona un editor y comprueba que los resultados coincidan con ese editor.
4. Combina filtros de categoría y editor y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, comprueba el comportamiento acordado para combinarlas.
5. Prueba una combinación sin juegos coincidentes y revisa el estado vacío. Borra o restablece los filtros y comprueba que vuelva a aparecer la lista completa.
6. Cuando termines, pídele a Copilot que detenga el servidor de desarrollo que ha iniciado para esta sesión:

    ```plaintext
    Detén el servidor de desarrollo y cierra el canvas de navegador.
    ```

## Conserva esta sesión para las siguientes lecciones

Todavía no crees ni combines la solicitud de filtrado. Conserva esta sesión, el árbol de trabajo y la rama para las lecciones 4 a 8. A continuación, aplicarás instrucciones personalizadas al código de filtrado y añadirás mejoras a la habilidad y al agente de QA antes de crear y combinar la solicitud en la lección 8. Puedes dejar la sesión inactiva cuando hayas detenido el servidor de desarrollo y volver a ella para la siguiente lección.

## Resumen y siguientes pasos

Has utilizado distintos modos de agente para crear y revisar una función. En esta lección:

- has iniciado una sesión de agente a partir de una incidencia de GitHub;
- has definido los requisitos en el modo **Plan**;
- has implementado la nueva función en el modo **Autopilot**;
- has revisado el código;
- has comprobado manualmente la función en un canvas de navegador.

A continuación, profundizarás en cómo generar código de acuerdo con las prácticas documentadas mediante [instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
