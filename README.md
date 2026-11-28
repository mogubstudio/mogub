<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="banner-oscuro.webp">
    <source media="(prefers-color-scheme: light)" srcset="banner-claro.webp">
    <img src="banner-oscuro.webp" width="720" alt="MOGUB · Toda tu IA, en tu equipo.">
  </picture>
</p>

<p align="center">
  <a href="https://mogub.app/instalar"><img alt="Instalar gratis" src="https://img.shields.io/badge/Instalar-gratis-8b6cff?style=for-the-badge"></a>
  <a href="https://www.npmjs.com/package/@mogub/mcp"><img alt="npm @mogub/mcp" src="https://img.shields.io/npm/v/%40mogub%2Fmcp?style=for-the-badge&logo=npm&label=npm&color=cb3837"></a>
  <a href="https://github.com/mogubstudio/mogub#conectar-por-mcp"><img alt="Servidor MCP" src="https://img.shields.io/badge/MCP-servidor-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white"></a>
  <a href="https://github.com/mogubstudio/mogub-skill"><img alt="Skill para Claude Code" src="https://img.shields.io/badge/Skill-Claude_Code-d97757?style=for-the-badge&logo=claude&logoColor=white"></a>
</p>

# Mogub — tu estudio de IA local

**Gratis para empezar · Windows 10/11 · Recomendado: gráfica NVIDIA RTX**

👉 **[Instalar Mogub gratis](https://mogub.app/instalar)** — un comando en PowerShell · [mogub.app](https://mogub.app) · [Documentación](https://mogub.app/docs/)

## Qué puedes hacer

| | |
|---|---|
| 🌐 Webs y programas | Describe lo que quieres y obtén una web lista o un programa funcionando con vista previa |
| 🎨 Imagen | Crear, editar con instrucciones, quitar fondos y partir de un boceto |
| 🎬 Vídeo y 3D | Anima imágenes y convierte una foto en un modelo 3D |
| 🎙️ Voz | Conversación en tiempo real con el orbe, en español |
| 🔎 Búsqueda | Pregunta a la web y recibe una respuesta con fuentes |
| 📚 Documentos | Pregunta a tus PDF, Word y notas |
| 🧠 Entrenar | Ajusta tu propio modelo con tus datos |
| 🔌 Conectar | API compatible con OpenAI y servidor MCP (Claude, Cursor…) |

## Empezar en 3 pasos

1. Abre PowerShell y pega `irm https://mogub.app/instalar.ps1 | iex`.
2. Mogub arranca y se abre solo.
3. El doctor `>_` instala lo que falte. ¡A crear!

## Conectar por MCP

Usa tu Mogub desde Claude, Cursor o cualquier cliente MCP con el conector [`@mogub/mcp`](https://www.npmjs.com/package/@mogub/mcp) (Node 18 o superior):

```json
{
  "mcpServers": {
    "mogub": { "command": "npx", "args": ["-y", "@mogub/mcp"] }
  }
}
```

Herramientas: `listar_modelos`, `chatear`, `generar_imagen`, `buscar_web` y `transcribir`.
Mogub tiene que estar abierto. La API y el conector MCP son parte del plan **Pro**.

## Skill para Claude Code

Lleva el orbe de Mogub a **tu propio proyecto**: lo pulsas en tu web mientras la desarrollas, le pides cosas a
Claude Code y Claude modifica ese proyecto. Captura de pantalla, errores de consola y acciones rápidas incluidas.

```
/plugin marketplace add mogubstudio/mogub-skill
/plugin install mogub@mogub
```

Después, en la carpeta de tu proyecto, pídele a Claude Code: «instala mogub aquí».
La skill es gratis, pero [Claude Code](https://code.claude.com/docs/es/quickstart) necesita un plan de pago de Claude (Pro o Max) o una clave de API de Anthropic: con la cuenta gratuita de Claude no se puede iniciar sesión en Claude Code. Más detalles en [mogub-skill](https://github.com/mogubstudio/mogub-skill).

## Planes

**Gratis** para siempre · **Pro** 9 €/mes · **Estudio** 29 €/mes — [ver planes](https://mogub.app/#planes)

---

<sub>Mogub es software propietario: © 2026 Mogub, todos los derechos reservados. Este repositorio solo contiene información pública del producto; el código fuente no es público.</sub>
