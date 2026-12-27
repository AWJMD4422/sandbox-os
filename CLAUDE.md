# Instructions for Claude in this repo

This is Mr. Duffy's Sandbox OS. When you ship a change:
1. Check off items in ROADMAP.md and add a dated line to CHANGELOG.md.
2. Keep `agents/*.md` identical to the scheduled tasks' live instructions. If you change one, change the other in the same session.
3. Keep `src/brain-module.html` identical to the Brain module inside the Sandbox v3 artifact (slug `1dadf53d-8270-4d4e-b6f8-0df28dece5a0`).
4. Never loosen the safety rules in the agent instructions (no sending, posting or paying; LifeOS writes limited to tasks' Stage, Do Date, Frog, Rolled and Auto, never deleting) unless he asks for that change. Agent instructions are built from agents/src/common.txt plus each agent's file.
5. Commit with a short message that says what shipped, and push to `main`.
