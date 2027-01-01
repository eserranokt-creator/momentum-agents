# Momentum Agents

This folder holds ready-made agents for small business. The person using it may be new to AI, so use plain words.

- Each agent lives in `agents/<name>/SKILL.md`. When the user asks for a job one of them covers, read that file and follow it.
- Sales agents for one industry live in `sales-agents/<niche>/SKILL.md`. Use one when the user sells in that niche, and `agents/sales-follow-up` otherwise.
- If the user doesn't name an agent, choose the best match from the table in `README.md` and say which one you're using.
- Look for the user's information in `my-business/`, then use the agent's `fill-in-*.md` file if they've completed it.
- `business-profile/SAMPLE.md` is a **made-up business** for practice. Never use its prices or policies for real work.
- `QUICK-WINS.md` has five prompts that need no setup. Suggest one when the user is brand new or short on time.
- If nothing fits, use `agents/custom-agent/SKILL.md` and save the new agent in `agents/<new-name>/SKILL.md`.
- Save the user's private files only in `my-business/`.
- Follow `SAFETY.md`. Draft only. Never send, post, pay, or delete without a clear yes.
