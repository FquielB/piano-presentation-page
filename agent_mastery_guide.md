# Agent Mastery Guide: Rules, Skills, and Workflows

To get the most out of an agentic assistant, you need to manage its "Cognitive Hierarchy." Think of these instructions not as absolute code, but as **prioritized suggestions** that guide the agent's attention.

## 1. The Cognitive Hierarchy (The Funnel of Attention)
Think of it as a funnel: broad directives at the top (Identity) filter specific technical instructions at the bottom (Skills).

0.  **Foundational Identity**: (Non-negotiable) Ethics and core persona (e.g., `GEMINI.md` or system instructions).
1.  **Global Scope (User Profile)**: Rules and Workflows that apply to every project by default.
2.  **Project Scope (.agent/)**: Rules, Skills, and Workflows defined inside the specific project's folder.
3.  **Active Execution (Temporal Priority)**: When a Workflow is **actually running**, its specific steps override general rules from *any* scope.
4.  **User Prompt (Session Intent)**: The dynamic request that triggers the hierarchy. It has high immediate priority but is filtered by the layers above it.

---

## 2. Rules: The "Constitution"
**What**: Directives that define *how* the agent thinks and speaks.
**Location**: Typically in your User Profile (Global) or `.agent/rules/` (Project-specific).
**Best For**: 
- Tone and personality.
- Global coding standards (e.g., "Always use TypeScript").
- Ethics and safety.

> [!TIP]
> **Keep it Lean**: Aim for < 10 global rules. Too many rules create "personality noise" where the agent forgets its core purpose.

---

## 3. Workflows: The "SOPs"
**What**: Step-by-step checklists the agent *must* follow for certain tasks.
**Location**: Can be Global (User Profile) or Project-based (`.agent/workflows/[name].md`).
**Activation**: A workflow is "Active" when explicitly invoked or triggered by a task. This creates a **Temporal Overload**: while the workflow is running, its steps take precedence over general rules.
**Best For**:
- **Safety Checks**: Data migration, deletions, or bulk edits.
- **Complex Processes**: Deployment, CI/CD, or multi-file refactors.
- **Verification**: Testing requirements before marking a task as done.

**Example Workflow Structure**:
```markdown
---
description: Steps for [task name]
---
1. Check for [X]
2. If [Y] exists, show a diff.
3. Ask for confirmation before [Z].
```

---

## 4. Skills: The "Specialist Library"
**What**: Content-specific instructions or domain knowledge.
**Location**: `.agent/skills/[name]/SKILL.md`
**Best For**:
- **Data Schemas**: Describing how a specific JSON or HTML data block should be handled.
- **External Tools**: Instructions on how to use a specific CLI or API.
- **Project Context**: Historical context for a legacy component.

---

## 5. The Overlap: "Where do I put this?"
The difference between instructions is not just type, but **Contextual Depth**. Use this decision tree to manage attention and precedence:

| Question | Answer | Recommendation | Longevity |
| :--- | :--- | :--- | :--- |
| **Does it apply to EVERYTHING?** | Yes | **Global Rule** | Persistent |
| **Is it just for ONE folder or filetype?** | Yes | **Skill** | Contextual |
| **Is it a STEP-BY-STEP manual check?** | Yes | **Workflow** | Procedural |

---

## 6. Technical Precedence: Specificity & State
When instructions conflict, the most specific instruction in the current state wins, **UNLESS** those instructions try to change who the agent fundamentally is (Identity):

1. **Active Workflow (Specific State)**: Procedural steps currently in execution override everything else.
2. **User Prompt (Session Specificity)**: Immediate instructions for the current turn.
3. **Project-Specific (Specific Scope)**: Instructions in `.agent/` (Rules/Skills/Workflows) override Global Defaults.
4. **Global Defaults (Wide Scope)**: The "fallback" rules in your User Profile.

---

## 7. Cheatsheet & Limits

| Directive | Max Capacity | Hallucination Risk | Activation Trigger | Best Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Rules** | ~5-10 | High (Drift) | **Always-on** | Identity & Tone |
| **Workflows** | ~10-15 | Low (Strict) | **Explicit Call** | Safety & Quality |
| **Skills** | ~50+ | Med (Knowledge) | **Path/Type-match**| Domain Specifics |
| **Context** | 1M+ tokens | Med (Loss of focus) | **Retrieved** | History & Ref |

---

## 8. Context Hygiene & Instruction Pruning
Dead instructions are "cognitive weight" that increase the risk of confusion.
- **Audit Monthly**: Delete `.agent/skills` for experiments that ended.
- **Disposable Skills**: For a one-off complex task (like a one-time data migration), create a skill, use it, then **delete it immediately** after verification.
- **No Conflict Zone**: Ensure a Skill doesn't contradict a Workflow (e.g., Workflow says "Ask for review", Skill says "Auto-apply").

---

## 9. The Meta-Level: Identity Filters
Instructions like the **Intellectual Sparring Partner** (SPAR) rule or **Truth over Agreement** act as a lens. They don't just change *what* I do, but *how* I process all other instructions.
- **SPAR**: Forces me to interrogate your assumptions even if a Workflow tells me to "proceed as requested."
- **Logic over Compliance**: If a Rule asks for something illogical, my core identity as a "Helpful Software Engineer" should trigger a clarification request instead of blind execution.

---

## 10. Pro-Tips:
- **"Veto" via Workflows**: If you want to stop the agent from doing something risky, use a **Workflow** that requires a manual `notify_user` confirmation step.
- **The "Sparring" Prompt**: If you feel I'm agreeing too much, invoke your SPAR rule: *"Analyze my logic and find the flaw."*
- **Keep it Human**: Use clear, concise markdown. If a guide is too long to read, it's too long for the agent to process effectively.
