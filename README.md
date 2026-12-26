# Unity Antigravity AI Skill

An Antigravity agent skill for building, debugging, optimizing, and reviewing Unity games.

## Install

Copy the skill directory into an Antigravity workspace:

```bash
mkdir -p .agent/skills
cp -r unity-game-development .agent/skills/
```

Or clone this repository and point Antigravity at the `unity-game-development/SKILL.md` file.

## Included

- Unity project conventions
- C# implementation patterns
- Scene and prefab guidance
- Physics and input guidance
- UI Toolkit and addressables conventions
- Performance and memory review checklists
- Testing and test runner workflows
- Structured handoff and verification workflow

## Skill location

```text
.agent/skills/unity-game-development/SKILL.md
```

## Example prompts

- "Create a third-person character controller with grounded movement and jump buffering."
- "Review this Unity project for performance and memory leaks."
- "Add a save system using ScriptableObjects and JSON."
- "Write Edit Mode and Play Mode tests for this gameplay feature."
