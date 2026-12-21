---
title: "Lección 12 - Implementa el sitio con GitHub Pages"
description: "Usa la aplicación GitHub Copilot para configurar un flujo de trabajo de Pages, revisar su solicitud de cambios y comprobar el Space Quiz publicado."
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Dale a Space Quiz una dirección pública mediante su implementación con GitHub Pages. Copilot puede preparar el flujo de trabajo y orientar la implementación, pero tú eres responsable de revisar los cambios y confirmar que el sitio esté en línea.

En esta lección:

- pedirás a Copilot que configure una implementación de GitHub Pages;
- revisarás el flujo de trabajo y la solicitud de cambios antes de fusionarla;
- seguirás la implementación y comprobarás el sitio publicado.

## Escenario

Space Quiz ya está en un repositorio de GitHub, pero sus usuarios necesitan una forma sencilla de probarlo. Publicar el sitio de un único archivo con GitHub Pages lo pone a disposición mediante una URL pública sin añadir un servidor ni una dependencia de tiempo de ejecución.

## Pide a Copilot que prepare la implementación

> [!WARNING]
> Crear una solicitud de cambios puede confirmar y enviar código. Revisa la configuración de aprobaciones y el repositorio de destino antes de enviar esta petición. Con **Aprobar todo**, no esperes una confirmación independiente.

En la sesión de la aplicación Copilot de `space-quiz`, envía esta petición:

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## Revisa el flujo de trabajo y la solicitud de cambios

1. Confirma que el README se añade solo si el repositorio todavía no tiene uno.
2. Revisa los cambios de la solicitud de cambios, incluidos los pasos de compilación e implementación del flujo de trabajo, los activadores y los permisos.
3. Confirma que el flujo de trabajo se implementa desde la rama predeterminada, no desde una solicitud de cambios sin fusionar.
4. Solicita las correcciones necesarias y revisa el diff actualizado. Espera a que superen las comprobaciones necesarias de la solicitud de cambios antes de autorizar la fusión.

## Autoriza la fusión y la implementación

> [!WARNING]
> La siguiente petición autoriza al agente a fusionar la solicitud de cambios revisada, cambiar la configuración de Pages del repositorio y publicar el sitio. Envíala solo después de completar la revisión y confirmar el repositorio y la solicitud de cambios. La configuración de aprobaciones puede permitir estas acciones sin otra petición de confirmación.

Sustituye `<PR_NUMBER>` por el número de la solicitud de cambios que revisaste y luego envía esta petición por separado:

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![Diagrama de tres etapas: una solicitud de cambios fusionada de space-quiz; una ejecución correcta de GitHub Actions para desplegar el sitio web con los pasos Compilar el sitio web, Cargar el artefacto y Desplegar en Pages; y el Space Quiz publicado en yourname.github.io/space-quiz/.](../../../_images/first-steps-app-pages-deploy.svg)

## Comprueba la implementación

1. Sigue la ejecución de implementación de GitHub Actions hasta que finalice correctamente.
2. Abre la URL indicada y confirma que Space Quiz se carga.

Si el agente no puede activar Pages o fusionar la solicitud de cambios, sigue las instrucciones específicas que proporcione. No des por terminada la tarea hasta que la implementación finalice y el sitio publicado se cargue.

## Resumen y próximos pasos

Ahora tu Space Quiz está disponible como sitio publicado y has comprobado la implementación en lugar de confiar en el informe del agente. Continúa con [la Lección 13: Revisión y próximos pasos][next-lesson].

[next-lesson]: ../13-review/
