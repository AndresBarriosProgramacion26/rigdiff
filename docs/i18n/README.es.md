Traducción del [README en inglés, versión 7bca680](https://github.com/Sabdikay/rigdiff/blob/7bca68054c0c9fe6cdeffabda6801d830f64ec87/README.md).

<div align="center">

<img src="../icon.svg" width="84" alt="">

# rigdiff

### ¿Tu agente funciona peor o cambió la configuración?

**Un `git diff` para la configuración de tu agente de programación.**

[Pruébalo](#pruébalo) · [Añade tu agente](#falta-tu-agente-añade-un-archivo) · [Para agentes de programación](#para-agentes-de-programación) · [Privacidad](../PRIVACY.md)

</div>

La semana pasada el agente ejecutaba las pruebas. Hoy ya no lo hace.

Quizá cambió el modelo. Quizá alguien del equipo editó una línea en `AGENTS.md`. **O quizá el propio agente reescribió sus reglas.**

rigdiff registra los cambios en la configuración de tus agentes. Guarda una copia de referencia cuando todo funcione bien y compárala después para ver qué cambió. Si activas el registro de sesiones, también podrás saber cuándo hizo el cambio el agente.

![Demostración. rigdiff snapshot guarda la configuración. Una semana después el agente deja de ejecutar las pruebas. rigdiff compare good muestra que Claude Code cambió la instrucción de ejecutar todas las pruebas antes de cada commit por la de ejecutarlas cuando fuera pertinente. También se añadió una habilidad de despliegue.](../demo.gif)

*Salida real de una sesión simulada.*

**Mira el video** (99 segundos, con sonido):

https://github.com/user-attachments/assets/d83f06c8-9a4a-422c-bab6-ec4475fed170

Se ejecuta en tu equipo. No requiere cuenta ni dependencias, no envía telemetría ni hace llamadas a modelos.

## Pruébalo

En cualquier proyecto Git, sin instalar ni guardar nada antes:

```sh
npx rigdiff since "last week"
```

```diff
  AGENTS.md  changed in 3f2a91c by Sam, 2026-12-20: docs: tidy up
-   Run all tests before committing.
+   Run tests when relevant.
```

Este comando consulta el historial de Git. Para incluir también tu carpeta personal y los archivos que Git no controla, guarda una instantánea cuando el agente funcione bien:

```sh
npx rigdiff snapshot --name good   # on a day the agent behaves
npx rigdiff compare good           # on a day it doesn't
```

Para dejarlo instalado, ejecuta `npm install -g rigdiff`. Después basta con escribir `rigdiff`. Necesitas Git y Node.js 22.18 o posterior en macOS o Linux.

## Cuándo usarlo

| Situación | Qué puedes comprobar |
| --- | --- |
| **«De un día para otro dejó de entenderme»** | Descarta cambios en tu configuración antes de atribuir el problema al modelo. |
| **El agente reescribió sus reglas** | Activa el [registro de sesiones](../RECORDING.md) para saber qué agente editó `AGENTS.md`, una habilidad o una regla, y cuándo. |
| **Alguien del equipo editó las reglas** | Identifica la línea que cambió, incluso en un `AGENTS.md` de una subcarpeta. |
| **Una habilidad nueva influye en sus respuestas** | Revisa qué se añadió al proyecto o a tu carpeta personal. |
| **Estás revisando una rama** | `rigdiff since main` muestra cómo cambian las instrucciones de los agentes en esa rama. |
| **Vas a actualizar** | Guarda una referencia, actualiza y prueba los cambios uno por uno. |

## Qué supervisa

| Agente | Archivos |
| --- | --- |
| **Claude Code** | `CLAUDE.md`, `AGENTS.md`, reglas, habilidades, subagentes, comandos, estilos de salida, `.mcp.json`, configuración |
| **Codex CLI** | `AGENTS.md`, `AGENTS.override.md`, habilidades, hooks, `config.toml` |
| **Gemini CLI** | `GEMINI.md`, configuración |
| **GitHub Copilot** | `copilot-instructions.md`, `.github/instructions`, `AGENTS.md`, prompts, agentes, habilidades, hooks, MCP, configuración |
| **Cursor** (ahora Grok Build) | `.cursor/rules`, `.cursorrules`, `AGENTS.md`, habilidades, agentes, comandos, hooks, MCP, permisos, aislamiento, archivos de exclusión |
| **Aider** | `CONVENTIONS.md`, `.aider.conf.yml`, `.aiderignore` |

Ejecuta `rigdiff agents` para ver qué agentes tienen archivos en el proyecto, sus subcarpetas o tu carpeta personal. Solo se muestran las líneas modificadas de los archivos de instrucciones. Como los archivos de configuración pueden contener secretos, rigdiff avisa cuando cambian sin mostrar ni copiar su contenido.

## ¿Falta tu agente? Añade un archivo

Cada agente se define en un pequeño archivo JSON que enumera lo que lee. No necesitas escribir código ni tener una cuenta del proveedor. Las pruebas detectan el archivo automáticamente.

```json
{
  "name": "Your agent",
  "docs": "https://example.com/docs/rules",
  "project": ["YOURAGENT.md", ".youragent/rules/**/*.md"],
  "home": [{ "dir": ".youragent", "files": ["rules/**/*.md"] }]
}
```

Guárdalo como [`agents/your-agent.json`](../../agents), ejecuta `npm test` y abre un pull request. [Guía paso a paso](../../agents/README.md) · [Agentes pendientes](https://github.com/Sabdikay/rigdiff/issues?q=is%3Aissue+is%3Aopen+label%3A%22add+an+agent%22)

Se aceptan pull requests preparados con un agente de programación. [AGENTS.md](../../AGENTS.md) contiene las instrucciones para el agente.

## ¿Con qué configuración se creó este commit?

Los hooks opcionales vinculan las sesiones de Claude Code y Codex con los commits que generaron, incluso si después los revertiste. También registran cuándo un agente modifica sus propias instrucciones.

```sh
npm install -g rigdiff
rigdiff init --agent claude          # preview
rigdiff init --agent claude --write  # install
rigdiff changes
```

[Configurar el registro de sesiones](../RECORDING.md)

## Para agentes de programación

Una sola llamada permite averiguar qué cambió en la configuración sin cargar las transcripciones:

```sh
npx -y rigdiff since "last week" --json   # from Git, nothing saved needed
npx -y rigdiff compare good --json        # fingerprints and field names, no file text
npx -y rigdiff compare good               # the same, with changed lines
```

[Formato JSON y guía de integración](../AGENTS.md)

## Qué no puede decirte

rigdiff solo ve tu entorno local. No detecta los cambios que un proveedor haga en sus servidores. Si algo cambió justo antes de un mal resultado, es una pista que conviene comprobar, no una prueba de la causa. Las instantáneas muestran los cambios y no restauran archivos. [Cómo funciona](../DESIGN.md)

## Cómo colaborar

La forma más rápida de contribuir es [añadir un agente](../../agents/README.md). También puedes elegir una [tarea para principiantes](https://github.com/Sabdikay/rigdiff/contribute) o contarnos [cuándo cambió el comportamiento de tu agente](https://github.com/Sabdikay/rigdiff/issues/new?template=agent-got-worse.yml).

Gracias a [todas las personas que han colaborado](https://github.com/Sabdikay/rigdiff/graphs/contributors). Tu primer pull request puede consistir en un solo archivo pequeño.

Si rigdiff te ahorró una tarde de trabajo, una estrella ayudará a otras personas a encontrarlo.

[Cómo contribuir](../../CONTRIBUTING.md) · [Seguridad](../../SECURITY.md) · [Uso responsable](../USAGE.md) · [Código de conducta](../../CODE_OF_CONDUCT.md) · [Apache-2.0](../../LICENSE)

<sub>rigdiff es un proyecto independiente. No está afiliado a Anthropic, OpenAI, Google ni a ningún otro proveedor mencionado aquí, y ninguno de ellos lo respalda.</sub>
