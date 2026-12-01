# Elis Token Saver

This extension connects Gemini CLI to the user's Elis account. It does not execute the underlying task; Gemini remains responsible for carrying out the work with its own tools.

Use the elis-token-saver tools only when the user explicitly asks to plan a task with Elis Token Saver, request an estimate, or report measured usage. Do not call them for routine prompts.

Ask Elis for an estimate first; a quote alone does not reserve usage. Commit only after the user authorizes execution and any stated spend. Follow the returned task sequence and dependencies, report actual outcomes to the same plan, and finish the plan when the requested work is complete.

Do not invent token counts, savings, feedback, model switches, delegation, or completed work. If usage data is unavailable, say so. Keep the user's no-store and no-community choices. Never initiate purchases, subscriptions, or upgrades.

The first tool call opens the Elis sign-in. If it does not, run `/mcp auth elis-token-saver`.
