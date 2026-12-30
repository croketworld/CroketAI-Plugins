<h1 align="center">CroketAI-Plugins</h1>

<p align="center"><b><a href="#es">Español</a> · <a href="#en">English</a></b></p>

---

<a id="es"></a>

## Español

Este repositorio es el catálogo de extensiones para CroketAI. Contiene una lista de plugins y una ficha con los datos de cada uno.

> **En preparación.** CroketAI todavía no se puede descargar. El exportador y el revisor ya tienen contenido; de los otros dos solo está la ficha.

[Extensiones](#es-extensiones) · [Cómo funciona](#es-funcionamiento) · [Créditos y licencia](#es-licencia)

<a id="es-extensiones"></a>

### Extensiones

| Extensión | Para qué servirá | Comandos |
| --- | --- | --- |
| [Exportador Markdown/PDF](manifests/croket-markdown-export.plugin.json) | Guardar conversaciones con índice y código resaltado | `/export-md`, `/export-pdf` |
| [Revisor Git Local](manifests/croket-git-review.plugin.json) | Revisar cambios y proponer mensajes de commit | `/git-review`, `/git-commit-msg` |
| [Puente Servidores MCP](manifests/croket-mcp-bridge.plugin.json) | Usar herramientas MCP locales y remotas | `/mcp-list`, `/mcp-call` |
| [API Soporte CroketWorld](manifests/croket-support-api.plugin.json) | Consultar la documentación y el estado del soporte | `/support-status`, `/support-docs` |

<a id="es-funcionamiento"></a>

### Cómo funciona

- [`indexes/CroketAI-1.0.0-plugins.json`](indexes/CroketAI-1.0.0-plugins.json) es la lista para una versión concreta.
- [`indexes/CroketAI-latest-plugins.json`](indexes/CroketAI-latest-plugins.json) es la lista más reciente. Se usa cuando no hay una para tu versión.
- La carpeta `manifests` guarda la ficha de cada extensión.
- La carpeta `skills` guarda las instrucciones de las extensiones de tipo `Skill`.

Para que CroketAI instale una extensión, su ficha tiene que estar completa:

| Tipo | Qué necesita |
| --- | --- |
| `Skill` | `contentUrl`, la dirección de su `SKILL.md` en este repositorio, y `contentSha256`, su huella |
| `McpServer` | `command`, el programa que abre, con `mcpArguments`; o `mcpTransport` con el valor `Http` y `baseUrl` |
| `HttpApi` | `baseUrl`, que empiece por https, y `endpoints` |

Al cambiar el contenido hay que subir la versión en la ficha y en los dos índices. Si cambia sin subirla, CroketAI no lo aplica.

La biblioteca [Crkw.Plugins](https://github.com/croketworld/Crkw.Plugins) sabe leer este catálogo.

<a id="es-licencia"></a>

### Créditos y licencia

Creado por [CroketWorld](https://croket.tech). El repositorio no incluye una licencia. Puedes leer el código, pero no hay permiso escrito para reutilizarlo; si te interesa, pregunta antes.

---

<a id="en"></a>

## English

This repository is the catalogue of extensions for CroketAI. It contains a list of plugins and a file with the details of each one.

> **In preparation.** CroketAI cannot be downloaded yet. The exporter and the reviewer already have content; the other two only have their description.

[Extensions](#en-extensions) · [How it works](#en-how-it-works) · [Credits and licence](#en-licence)

<a id="en-extensions"></a>

### Extensions

| Extension | What it will be for | Commands |
| --- | --- | --- |
| [Markdown/PDF exporter](manifests/croket-markdown-export.plugin.json) | Saving conversations with an index and highlighted code | `/export-md`, `/export-pdf` |
| [Local Git reviewer](manifests/croket-git-review.plugin.json) | Reviewing changes and suggesting commit messages | `/git-review`, `/git-commit-msg` |
| [MCP server bridge](manifests/croket-mcp-bridge.plugin.json) | Using local and remote MCP tools | `/mcp-list`, `/mcp-call` |
| [CroketWorld support API](manifests/croket-support-api.plugin.json) | Checking the documentation and the support status | `/support-status`, `/support-docs` |

<a id="en-how-it-works"></a>

### How it works

- [`indexes/CroketAI-1.0.0-plugins.json`](indexes/CroketAI-1.0.0-plugins.json) is the list for a specific version.
- [`indexes/CroketAI-latest-plugins.json`](indexes/CroketAI-latest-plugins.json) is the latest list. It is used when there is none for your version.
- The `manifests` folder holds each extension's file.
- The `skills` folder holds the instructions of the `Skill` extensions.

For CroketAI to install an extension, its file must be complete:

| Kind | What it needs |
| --- | --- |
| `Skill` | `contentUrl`, the address of its `SKILL.md` in this repository, and `contentSha256`, its fingerprint |
| `McpServer` | `command`, the program it opens, with `mcpArguments`; or `mcpTransport` set to `Http` and `baseUrl` |
| `HttpApi` | `baseUrl`, starting with https, and `endpoints` |

When the content changes, raise the version in the file and in both indexes. If it changes without a new version, CroketAI does not apply it.

The [Crkw.Plugins](https://github.com/croketworld/Crkw.Plugins) library can read this catalogue.

<a id="en-licence"></a>

### Credits and licence

Created by [CroketWorld](https://croket.tech). The repository does not include a licence. You can read the code, but there is no written permission to reuse it; if you are interested, ask first.
