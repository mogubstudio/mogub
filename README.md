<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mogubstudio/mogub/main/banner-oscuro.webp">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mogubstudio/mogub/main/banner-claro.webp">
    <img src="https://raw.githubusercontent.com/mogubstudio/mogub/main/banner-oscuro.webp" width="720" alt="MOGUB · Toda tu IA, en tu equipo.">
  </picture>
</p>

<p align="center">
  <a href="https://mogub.app/instalar"><img alt="Instalar gratis" src="https://img.shields.io/badge/Instalar-gratis-8b6cff?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/@mogub/mcp"><img alt="npm @mogub/mcp" src="https://img.shields.io/npm/v/%40mogub%2Fmcp?style=for-the-badge&logo=npm&label=npm&color=cb3837"></a>
  <a href="https://github.com/mogubstudio/mogub#conectar-por-mcp"><img alt="Servidor MCP" src="https://img.shields.io/badge/MCP-servidor-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"></a>
</p>

<h1 align="center">The Hackable OS</h1>

<p align="center"><b>Un sistema operativo de Mogubs que vive en tu equipo y se deja trastear.</b><br>
Tus modelos, tus reglas: ábrelo, pregúntale, conéctalo, entrénalo. Lo tuyo se queda en casa.</p>

**Gratis para empezar · Windows 10/11 · Recomendado: gráfica NVIDIA RTX**

👉 **[Instalar Mogub gratis](https://mogub.app/instalar)** — un comando en PowerShell · [mogub.app](https://mogub.app) · [Documentación](https://mogub.app/docs/)

## Hecho para trastear

| | |
|---|---|
| 🫧 **Un escritorio propio** | Se instala con un comando, deja un orbe en tu pantalla y al entrar tienes ventanas, dock y programas |
| ⌨️ **Terminal y Ejecutar** | Mogub CLI dentro del escritorio y `Win+R` para abrir cualquier cosa por su nombre |
| 🧩 **Los modelos que quieras** | Detecta e instala de Ollama, LM Studio y Hugging Face. Cámbialos cuando te apetezca |
| 🔌 **Conéctalo a lo tuyo** (Pro) | API compatible con OpenAI y servidor MCP para Claude, Cursor y compañía |
| 🧠 **Entrénalo** (Pro) | Ajusta un modelo con tus propios datos |
| ✳️ **Métete en tus proyectos** | Jaspe, Walktra y Hyperlapse se añaden como skills de Claude Code (Claude va con tu cuenta) |
| 🌐 **Sal al navegador** | Ópalo te acompaña en cada página, con tu permiso |

<sub>Mogub funciona sobre Windows 10 y 11: no sustituye a tu sistema, monta el suyo encima. «Hackable» por lo que puedes
hacer con él; no es código abierto.</sub>

## Qué puedes hacer

| | |
|---|---|
| 🌐 Webs y programas | Describe lo que quieres y obtén una web lista o un programa funcionando con vista previa |
| 🎨 Imagen | Crear, editar con instrucciones, quitar fondos y partir de un boceto |
| 🎬 Vídeo y 3D | Anima imágenes y convierte una foto en un modelo 3D |
| 🎙️ Voz | Conversación en tiempo real con el orbe, en español |
| 🔎 Búsqueda | Pregunta a la web y recibe una respuesta con fuentes |
| 🫧 Brainmap | Tu segundo cerebro: pregunta a lo que has guardado y mira de dónde sale |
| 📚 Documentos | Pregunta a tus PDF, Word y notas |
| 🧠 Entrenar | Ajusta tu propio modelo con tus datos |
| 🔌 Conectar | API compatible con OpenAI y servidor MCP (Claude, Cursor…) |

## Empezar en 3 pasos

1. Abre PowerShell y pega `irm https://mogub.app/instalar.ps1 | iex`.
2. Aparece el orbe de Mogub en tu pantalla: dos pulsaciones y estás dentro.
3. El doctor `>_` instala lo que falte. ¡A crear!

## Los Mogubs

Cada apartado tiene un Mogub que lo lleva, y en el taller hay más: **Papelito** (notas que se comparten por enlace),
**Blob** (guarda y encuentra lo que le eches), **Timbre** (diseña voces nuevas a partir de una descripción) y otros.
[Verlos todos](https://mogub.app/mogubs/)

## Ópalo, en tu navegador

La [extensión para Chrome y Edge](https://mogub.app/descargas/mogubs-extension.zip) pone a **Ópalo** en las páginas que
visitas: resume, explica y hace contigo los pasos, con tu permiso. Los demás Mogubs también se abren desde cualquier web.
Se descomprime y se carga con «Cargar descomprimida».

## Conectar por MCP

Usa tu Mogub desde Claude, Cursor o cualquier cliente MCP con el conector [`@mogub/mcp`](https://www.npmjs.com/package/@mogub/mcp) (Node 18 o superior):

```json
{
  "mcpServers": {
    "mogub": { "command": "npx", "args": ["-y", "@mogub/mcp"] }
  }
}
```

Herramientas: `listar_modelos`, `chatear`, `generar_imagen`, `buscar_web`, `transcribir`, `listar_mogubs` y `pedir_mogub`
(un encargo de texto a un Mogub, que lo piensa tu Claude o tu modelo local; no lee archivos ni publica nada).
Mogub tiene que estar abierto. La API y el conector MCP son parte del plan **Pro**.

## Mogubs para tus proyectos

Jaspe te acompaña dentro de tu propia web mientras la desarrollas: le pides cambios y Claude Code los hace en tu
proyecto. Se añade desde la app: **Mogubs → Añadir a un proyecto**. Necesita [Claude Code](https://code.claude.com/docs/es/quickstart)
con un plan de pago de Claude (Pro o Max) o una clave de API.

## Comunidad

Únete al [Discord de Mogub](https://discord.gg/Dn2uQ8taaf): ayuda, ideas, creaciones y un juego para coleccionar a los Mogubs.

## Planes

**Gratis** para siempre · **Pro** 29,99 €/mes, IVA incluido, para tres equipos — [ver qué incluye cada uno](https://mogub.app/planes)

---

<sub>Mogub es software propietario: © 2026 Mogub, todos los derechos reservados. Este repositorio solo contiene información pública del producto; el código fuente no es público.</sub>
