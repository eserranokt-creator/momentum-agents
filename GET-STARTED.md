# Get Started

![How it works: copy the agent, add your business, approve the work](images/how-it-works.png)

**Only have 5 minutes?** Skip all of this and do one of the [Quick Wins](QUICK-WINS.md).

You need a laptop and a Claude account. A free account works for your first few agents. Free plans have lower usage limits, and up to 5 projects.

## 1. Download the kit
On the main page of this repo, click the green **Code** button, then **Download ZIP**. Open the ZIP so you have a normal folder.

## 2. Fill in your Business Profile (10 minutes)
**Easy way:** let AI interview you with [quick win 5](QUICK-WINS.md#5-build-your-business-profile-by-talking), and talk instead of type.

**By hand:** Open `business-profile/TEMPLATE.md` in any text editor, such as Notes, TextEdit, Notepad, or Word. Fill in what you know and save your copy in the `my-business` folder.

Only want to practice today? Skip this and use `business-profile/SAMPLE.md`.

## 3. Build the agent (5 minutes)
We'll use Claude Projects. A project is a chat that remembers its job.

1. Go to [claude.ai](https://claude.ai), open **Projects**, and create a new one. Name it after the agent.
2. On GitHub, open the agent's `SKILL.md` and click the **copy** button at the top right of the file.
3. Paste the whole thing into the project's **instructions** and save. The few lines at the top between the dashes are a label. Leave them in.
4. Add your Business Profile to the project's **files**, plus the agent's `fill-in` file if you've done it.

That's an agent.

## 4. Test it before you trust it
Start a chat in the project and paste the test from that agent's `practice.md`. Compare the answer with "What a good answer looks like".

The practice tests use the made-up business, so use `SAMPLE.md` for them. **Take it out of the project before you do real work**, or the agent may quote the wrong prices.

## 5. Make it yours
When it gets something wrong, don't just fix the answer. Ask:

> What line should I add to your instructions so this doesn't happen again?

Paste that line into the project instructions. Do this five times and it starts to sound like you.

## Your first week

| Day | Do this |
|---|---|
| 1 | Build one agent and run its practice test |
| 2 | Add your Business Profile and give it one real job |
| 3 to 6 | Use it on real work. Each time it's wrong, add one line to the instructions. |
| 7 | Add up the minutes it saved. Keep it, fix it, or drop it. |

Wait until one agent earns its spot before you build a second.

---

## Other ways to use these files

**ChatGPT or another AI:** the same steps work in any tool with projects or custom assistants. Paste `SKILL.md` into the instructions and upload your files.

**As a Claude skill** (works in any chat, not just one project): put your Business Profile inside the agent's folder, compress the folder into a ZIP, and upload it in Claude's settings under skills. Keep the folder name as it is. Code execution must be turned on. See [Claude's guide to skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

**Claude Code or Cowork:** open this whole folder and say what you need, such as "use the invoice chaser on this file". The `CLAUDE.md` file tells it where everything is.

## When something's off

| Problem | Fix |
|---|---|
| It makes up prices or policies | The Business Profile isn't in the project's files, or that line is blank |
| It sounds like a robot | Paste in 3 things you really wrote |
| It quotes the made-up business | Remove `SAMPLE.md` from the project |
| It can't look things up | Turn on web search in the chat |
| It ignores a rule | Move the rule near the top, and make it one short sentence |
| The totals look wrong | Ask it to "redo the math with code and show each step" |
