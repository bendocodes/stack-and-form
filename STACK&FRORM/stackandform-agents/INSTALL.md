# Installing Stack&form Agents as a Cowork Skill

Two ways to use this system. Pick one.

---

## Option 1 — Use it as files (zero install)

Tell Claude in any chat:

> *"Read `STACK&FRORM/stackandform-agents/SKILL.md` and follow its routing."*

That's it. Claude reads the dispatcher, picks the right agent, and acts. Works today.

---

## Option 2 — Install as a real Cowork skill (auto-triggers)

This makes Claude pick up the skill automatically when you mention a Stack&form task — no need to point to the file every time.

### Steps

1. **Find your Claude user-skills folder.** On this machine it lives at:
   ```
   C:\Users\rebir\AppData\Roaming\Claude\local-agent-mode-sessions\skills-plugin\d90c9bdf-4ead-4aa6-b336-5a76f57d47a5\ec1a1a0b-9c1a-40ca-9e3b-cabf969779ab\skills\user\
   ```
   (The `skills\user\` subfolder may need to be created.)

2. **Copy the whole `stackandform-agents` folder into it.** The folder structure stays the same:
   ```
   skills\user\stackandform-agents\
     ├── SKILL.md            ← the dispatcher
     ├── ORCHESTRATOR.md
     ├── agents\
     │   ├── 01-INTAKE-AGENT.md
     │   └── … (all 8 + README)
     └── workflows\
         ├── website-launch.md
         ├── print-order.md
         └── bundle.md
   ```

3. **Restart Claude desktop.** The skill loads on startup.

4. **Test it.** In a fresh chat say: *"Someone just messaged Stack&form asking for a quote on a logo site."*
   Claude should auto-load the skill, route to Intake Agent, and respond in that role.

### Want me to do this for you?

Say *"install the Stack&form skill"* and I'll run a shell command to copy the folder into the right place. You restart Claude after.

---

## Option 3 — Package as a Cowork plugin (shareable)

If you ever want to share this system with other accounts or version-control it:

1. Use the `create-cowork-plugin` skill. Say: *"package the Stack&form agents as a plugin"*.
2. That outputs a `.plugin` file you can install on any machine with one click.
3. Good for future-you running this on a second computer.

---

## Updating the agents

Whichever option you pick, the source of truth is `STACK&FRORM/stackandform-agents/`. Edit there, then re-copy if you installed as a skill. Plugin route: rebuild the `.plugin` file.

Don't edit copies in the skills folder directly — you'll lose changes next time you sync.
