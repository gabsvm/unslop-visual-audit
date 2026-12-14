# Unslop Visual Audit Skill

Skill de auditoría visual basada en **unslop** con puerta de aprobación obligatoria de comparativa **Antes vs. Después** antes de permitir que un agente de IA modifique código fuente.

> Basada en **unslop** de Damir Sokolovsky ([@heydamir](https://x.com/heydamir) — https://heydamir.design/unslop), bajo licencia **CC BY 4.0**.

## ¿Qué contiene?
- `SKILL.md`: Protocolo paso a paso para auditar señales de UI generada por IA, definir la dirección y tokens de diseño, generar la comparativa lado a lado `@2x` con pines numerados y esperar aprobación explícita del usuario antes de editar código.
- `agents/openai.yaml`: Configuración y metadatos para entornos compatibles con OpenAI / ChatGPT Codex.
- `scripts/render_before_after_template.mjs`: Plantilla Playwright para renderizar tableros comparativos `@2x` **Antes vs. Después**.

## Instalación en otra PC

Clona el repositorio en la carpeta de skills del agente o harness que utilices:

### 1. Claude / Claude Code
```bash
git clone https://github.com/gabsvm/unslop-visual-audit.git ~/.claude/skills/unslop-visual-audit
```

### 2. OpenAI / ChatGPT Codex
```bash
git clone https://github.com/gabsvm/unslop-visual-audit.git ~/.codex/skills/unslop-visual-audit
```

### 3. Gemini / Antigravity
```bash
git clone https://github.com/gabsvm/unslop-visual-audit.git ~/.gemini/config/skills/unslop-visual-audit
```

*(En Windows, `~/` equivale a `C:\Users\<TuUsuario>`).*

## Requisito
Requiere tener instalada también la skill base `unslop` en `~/.claude/skills/unslop/` o `~/.gemini/config/skills/unslop/`.

## Cómo invocarla
Pídele a cualquier agente en tu prompt:
> *"Usa la skill unslop-visual-audit para revisar la pantalla de [Nombre] y entrégame la comparativa antes/después para que te dé mi aprobación antes de modificar código."*