# Tmux Mastery Course - Content Standards

## Mission
Create professional, practical tmux course content that's example-rich and immediately applicable to real-world workflows.

---

## Mandatory Lesson Structure

Every lesson MUST include these 12 sections in order:

### 1. Header & Metadata
```markdown
# Lesson [X]: [Title]

**Module:** Module [X] - [Name]
**Lesson Duration:** [15-30 minutes]
**Skill Level:** [Beginner/Intermediate/Advanced]
```

### 2. Learning Objectives
```markdown
## Learning Objectives

By the end of this lesson, you will be able to:
- [Specific measurable skill 1]
- [Specific measurable skill 2]
- [Specific measurable skill 3]
- [Specific measurable skill 4]
```

### 3. Overview
```markdown
## Overview

[2-3 paragraphs: What this lesson covers and context]

**Why This Matters:**
[Real-world relevance and practical applications]
```

### 4. Core Concepts
```markdown
## Core Concepts

### [Concept Name]
[Explanation with mental models and analogies]

**Key Points:**
- [Important detail 1]
- [Important detail 2]
```

### 5. Command Reference
```markdown
## Command Reference

### [Category]

**Basic Syntax:**
\`\`\`bash
tmux [command] [options]
\`\`\`

**Common Options:**
| Option | Description |
|--------|-------------|
| `-flag` | What it does |

**Examples:**
\`\`\`bash
# What this does
tmux command -flag value
\`\`\`
```

### 6. Practical Examples (MINIMUM 5)
```markdown
## Practical Examples

### Example 1: [Real-World Scenario]

**Scenario:** [The use case]

**Solution:**
\`\`\`bash
# Step-by-step with comments
tmux command
\`\`\`

**Result:** [What you'll see]

**When to Use:** [Practical application]

---

[Repeat for 5+ examples]
```

### 7. Hands-On Exercises (2-3 REQUIRED)
```markdown
## Hands-On Exercises

### Exercise 1: [Name]
**Difficulty:** [Easy/Medium/Hard]
**Time:** [X minutes]

**Task:**
[Clear objective]

**Steps:**
1. [Action 1]
2. [Action 2]

**Success Criteria:**
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]

**Solution:**
\`\`\`bash
[Complete working solution]
\`\`\`

**Explanation:**
[Why this solution works]
```

### 8. Real-World Use Cases (MINIMUM 3)
```markdown
## Real-World Use Cases

### Use Case 1: [Role/Industry]
[How professionals use this daily]

\`\`\`bash
# Actual workflow commands
tmux command
\`\`\`
```

### 9. Pro Tips & Best Practices (MINIMUM 5)
```markdown
## Pro Tips & Best Practices

### 💡 Tip 1: [Title]
[Expert insight]

### 💡 Tip 2: [Title]
[Expert insight]

**Best Practices:**
- ✅ DO: [Recommended approach]
- ❌ DON'T: [Anti-pattern]
```

### 10. Common Pitfalls (MINIMUM 3)
```markdown
## Common Pitfalls & Troubleshooting

### ⚠️ Pitfall 1: [Problem]
**Symptom:** [What you see]
**Cause:** [Why it happens]
**Solution:** [How to fix]
```

### 11. Quick Reference
```markdown
## Quick Reference

| Command | Description | Example |
|---------|-------------|---------|
| `tmux cmd` | What it does | `tmux cmd -flag` |

[Complete table of all commands from this lesson]
```

### 12. What's Next
```markdown
## What's Next

**Next Lesson:** [Link to next lesson]

You'll learn:
- [Topic 1]
- [Topic 2]

**Practice Before Moving On:**
- [Exercise 1]
- [Exercise 2]
```

---

## Content Standards

### Writing Style
- **Active voice** - "Create a session" not "A session can be created"
- **Professional but approachable** - Expert friend tone
- **Concise** - Every sentence adds value
- **Practical** - Always connect to real usage
- **Progressive** - Simple → Complex

### Code Standards
```bash
# ALWAYS include descriptive comments
# Format: Comment first, command second

# Create development session
tmux new-session -s dev -n editor

# Split for terminal
tmux split-window -h
```

### Example Standards
Every example MUST be:
- ✅ Copy-paste ready (runnable as-is)
- ✅ Include expected output
- ✅ Explain what and why
- ✅ Show real-world context
- ✅ Cover common variations

### Visual Standards
Use clean ASCII diagrams:
```
Session: myproject
├── Window 0: editor
│   ├── Pane 0: vim
│   └── Pane 1: terminal
├── Window 1: server
│   └── Pane 0: npm run dev
└── Window 2: git
    └── Pane 0: shell
```

### Technical Requirements
- ✅ Test every command
- ✅ Note version requirements
- ✅ Document platform differences
- ✅ Include error handling

---

## Module-Specific Guidelines

### Module 1: Fundamentals
- Focus on mental models and understanding
- Use analogies (browser tabs, workspaces)
- Simple but realistic examples
- Build confidence progressively

### Module 2: Automation
- Complete working scripts only
- Show before/after states
- Include error handling
- Real project scenarios

### Module 3: Collaboration
- Multi-user perspective
- Security considerations
- Communication patterns
- Permission/access control

### Module 4: Customization
- Visual previews (text-based)
- Before/after comparisons
- Complete .tmux.conf snippets
- Color codes and formatting

### Module 5: Integration
- Complete workflow integration
- Multiple tools together
- Real project structures
- CI/CD and deployment

---

## Exercise Guidelines

### Difficulty Levels

**Easy** (5-10 min)
- Single concept
- 3-5 steps max
- Clear criteria

**Medium** (15-20 min)
- Multiple concepts
- 5-10 steps
- Requires thinking

**Hard** (30+ min)
- Complex workflow
- Planning required
- Multi-tool integration

### Exercise Requirements
1. Clear objective
2. Step-by-step guidance
3. Checklist criteria
4. Complete solution
5. Explanation

---

## Quality Checklist

Before submitting, verify:

**Structure:**
- [ ] All 12 sections present
- [ ] Sections in correct order
- [ ] Proper markdown formatting

**Content:**
- [ ] 5+ practical examples
- [ ] 2-3 hands-on exercises
- [ ] 3+ real-world use cases
- [ ] 5+ pro tips
- [ ] 3+ common pitfalls
- [ ] Complete quick reference

**Quality:**
- [ ] All commands tested
- [ ] Clear explanations
- [ ] No typos
- [ ] Appropriate difficulty
- [ ] Links work

---

## Do's and Don'ts

### ❌ DON'T
- Skip mandatory sections
- Use <5 examples
- Include untested commands
- Write passive voice
- Be vague
- Skip expected output
- Forget WHY explanations
- Use complex examples too early

### ✅ DO
- Follow structure exactly
- Exceed minimums
- Test everything
- Use active voice
- Be specific
- Show results
- Explain HOW and WHY
- Build complexity progressively

---

## File Organization

### Naming Convention
```
[number]-[descriptive-name].md

Examples:
01-understanding-tmux-hierarchy.md
02-session-management.md
03-window-operations.md
```

### Internal Linking
```markdown
[Next Lesson](02-session-management.md)
[Module Index](../module-1/README.md)
[Example Script](../examples/startup.sh)
```

---

## Quality Standards

**This is professional course content** - Every lesson should be worthy of paid platforms like Udemy or Coursera.

**Students should feel:**
- ✅ Confident in industry-standard skills
- ✅ Excited to apply immediately
- ✅ Supported by examples
- ✅ Guided by expertise

**Core Principles:**
- Quality > Quantity
- Test everything
- Real-world focus only
- Professional yet approachable

---

## Reference Example

See `module-1/01-understanding-tmux-hierarchy.md` for complete example following all standards.

---

**Version:** 2.0
**Updated:** 2025-10-06
**Maintainer:** Marco's Tmux Course Team
