---
slug: es-es/real-world-development/app
title: "Aplicación GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La **[aplicación GitHub Copilot](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** es una aplicación de escritorio basada en Copilot CLI que integra el desarrollo con agentes en un único espacio de trabajo. Incluye sesiones de agentes en paralelo, modos de sesión intercambiables, canvases compartidos y gestión nativa de incidencias y solicitudes de incorporación de cambios de GitHub. También incluye **Agent Merge**, que guía las solicitudes de incorporación de cambios a través de las actualizaciones de base, los comentarios de revisión, las correcciones de integración continua (CI) y la combinación.

El taller sigue un flujo de trabajo continuo en Tailspin Toys:

1. Prepara el proyecto, instala la aplicación, conecta el repositorio y explora el espacio de trabajo y el backlog inicial.
2. Haz un cambio pequeño para mostrar las valoraciones con estrellas, revísalo en el navegador y combina manualmente tu primera solicitud de incorporación de cambios (PR).
3. Parte de la incidencia de filtrado, define el enfoque en el modo **Plan**, desarrolla la función en **Autopilot** y revisa el resultado en **Interactive**.
4. Actualiza las instrucciones del repositorio y aplícalas a la función de filtrado.
5. Personaliza la habilidad `quality-checks` existente y úsala para ejecutar las comprobaciones del proyecto.
6. Añade el servidor Model Context Protocol (MCP) de Playwright y utilízalo para explorar los filtros en un navegador.
7. Crea un agente personalizado de control de calidad (QA) para revisar los requisitos, la cobertura y las pruebas de verificación.
8. Revisa el cambio completo de filtrado y utiliza Agent Merge para combinar la segunda solicitud.
9. Comprueba si hay canvases disponibles; después, utiliza Database Explorer y crea y prueba un canvas de triaje respaldado por el repositorio. Si alguna función necesaria no está disponible, registra el bloqueo y utiliza la alternativa de solo lectura o continúa con el resumen.

Para simplificar el taller, crearás dos solicitudes: primero la de las valoraciones con estrellas y, después, la del filtrado, que incluirá las actualizaciones de instrucciones, la habilidad, el perfil de QA y las pruebas. Empieza cada una desde `main` actualizada. El trabajo de filtrado y calidad comparte una sesión, un árbol de trabajo y una rama para que puedas aprovechar lo que has hecho mientras exploras cada herramienta. En el ejercicio final del canvas continuarás en la misma sesión para centrarte en crear y probar la interfaz compartida, sin repetir el flujo de las solicitudes de incorporación de cambios.

## Lecciones

| Lección | Tema | Descripción |
|--------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Instala Node.js y crea una copia propia del proyecto Tailspin Toys |
| [1. Instala la aplicación Copilot][ex1] | Configuración | Instala la aplicación, conecta el proyecto y familiarízate con el espacio de trabajo |
| [2. Añade valoraciones con estrellas: una mejora rápida][ex2] | Primer cambio | Muestra las valoraciones existentes y el estado sin valoración, y combina la primera solicitud |
| [3. Modos de agente: Plan y Autopilot][ex3] | Modos de agente | Planifica la función a partir de la incidencia, impleméntala con Autopilot y revísala en Interactive |
| [4. Guía a Copilot con instrucciones personalizadas][ex4] | Contexto | Explora y actualiza las instrucciones, y aplícalas a los filtros |
| [5. Personaliza y utiliza una habilidad de comprobaciones de calidad][ex5] | Comprobaciones repetibles | Explora la habilidad existente, modifica el formato del informe y ejecútala |
| [6. Valida la funcionalidad con Playwright MCP][ex6] | Exploración del navegador | Configura MCP desde Customize y examina el comportamiento de los filtros |
| [7. Crea y utiliza un agente de QA][ex7] | Requisitos y cobertura | Crea y selecciona un perfil especializado y recopila las pruebas finales de verificación |
| [8. Crea y combina la solicitud de la función][ex8] | Revisión y combinación | Revisa los filtros, las instrucciones, la habilidad, el perfil de QA y las pruebas; después, utiliza Agent Merge para combinar la segunda solicitud |
| [9. Explora y crea canvases][ex9] | Colaboración | Utiliza Database Explorer y crea y prueba un canvas de triaje respaldado por el repositorio |
| [10. Conclusión y siguientes pasos][ex10] | Resumen | Repasa el flujo de trabajo, los resultados y otros recursos |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Un equipo con **macOS, Linux o Windows**
- [ ] [Git instalado][install-git] en el equipo

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye el agente, MCP, la revisión de código y las funciones de Copilot CLI que se utilizan en este taller, así que podrás completar todos los itinerarios con él.

> [!NOTE]
> Como la aplicación Copilot se ejecuta en tu equipo y no en un codespace, el [ejercicio de requisitos previos][ex0] te guiará para instalar Node.js y crear una copia del proyecto antes de instalar la aplicación.

> [!NOTE]
> Si utilizas Copilot Business o Copilot Enterprise, el administrador debe mantener habilitada la directiva **GitHub Copilot app**. Es una directiva independiente de la de Copilot CLI.

## Primeros pasos

**[Empieza por los requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
