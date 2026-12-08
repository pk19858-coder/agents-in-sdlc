---
title: "Lección 8 - Crea y combina la solicitud de la función"
description: "Revisa los filtros, las instrucciones, la actualización de la habilidad, el perfil de QA y las pruebas; después, crea una solicitud y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación de los filtros, las actualizaciones de instrucciones, la habilidad actualizada, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Ahora hay que revisarlos juntos y abrir una solicitud de incorporación de cambios. Combinaste manualmente la solicitud de las valoraciones con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las actualizaciones de instrucciones, la habilidad y el agente de QA en varias solicitudes. Para simplificar el taller, has mantenido todo el trabajo de filtrado y calidad en una sola sesión y rama, y lo incluirás en esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud;
- revisarás la solicitud completa de la función y las pruebas de verificación;
- autorizarás Agent Merge solo después de la revisión y confirmarás que la solicitud se ha combinado.

## Escenario

A lo largo del flujo de trabajo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la solicitud, pero mantener la autorización para combinarla bajo el control del desarrollador.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante para incorporar una solicitud de cambios en la aplicación GitHub Copilot. Cuando lo habilitas, la sesión de la aplicación lee la solicitud y resuelve los bloqueos: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y vuelve a aplicar los cambios sobre la rama base cuando hace falta. Después, combina la solicitud en cuanto GitHub lo permite. El proceso se ejecuta en segundo plano, continúa aunque reinicies la aplicación y se desactiva cuando la solicitud ya está combinada.

Hasta ahora has seleccionado **Merge pull request** personalmente. Agent Merge puede encargarse de esa tarea, pero todavía necesita tu autorización explícita para editar código y combinar cambios. Antes de otorgar permiso para combinar, revisa las acciones permitidas y el trabajo realizado.

## Deja que Agent Merge gestione la solicitud

Ya has creado y revisado todo el código. Vamos a dejar que Agent Merge gestione el proceso de la solicitud.

1. Utiliza el selector de agentes para elegir **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambiará a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable no lo inicia por sí solo.

Se iniciará el proceso de Agent Merge. El agente:

- creará la solicitud de incorporación de cambios con un título y una descripción;
- si has iniciado la sesión desde una incidencia, la incluirá en el cuerpo de la descripción;
- volverá a aplicar los cambios sobre la rama de destino o resolverá posibles conflictos;
- supervisará CI para comprobar que se superen todas las comprobaciones;
- supervisará la solicitud por si otros desarrolladores o la revisión de código de Copilot dejan comentarios, y realizará cambios para resolverlos;
- opcionalmente, combinará la solicitud cuando todo haya terminado correctamente.

Vamos a dejar que Agent Merge también combine la solicitud cuando se superen todas las comprobaciones.

5. Revisa las diferencias de la solicitud y las pruebas de verificación antes de conceder permiso para combinar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** esté marcado.
8. Pídele explícitamente al agente que combine la solicitud:

    ```plaintext
    Combina la solicitud cuando se hayan superado todas las comprobaciones y aprobaciones obligatorias. No omitas las protecciones del repositorio.
    ```

9. Supervisa el progreso y resuelve cualquier bloqueo que aparezca. Antes de continuar, comprueba que el estado de la solicitud sea **Merged**. Tener habilitado el permiso de combinación o un agente en ejecución no confirma que la solicitud se haya combinado.

> [!IMPORTANT]
> Agent Merge no omite las protecciones del repositorio ni los permisos que falten. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generar código, probarlo, validarlo y gestionar una solicitud de incorporación de cambios. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud;
- has revisado la solicitud completa de la función y las pruebas de verificación;
- has autorizado Agent Merge solo después de la revisión y has confirmado que se ha combinado la solicitud.

A continuación, [utilizarás un canvas existente y crearás uno de triaje][next-lesson] para explorar otra forma de inspeccionar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de incorporación de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
