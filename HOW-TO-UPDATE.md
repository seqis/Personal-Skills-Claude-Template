# Personal Context Skill - Setup & Maintenance Guide

## What This Is

This is a set of template files that teach Claude Code who you are as a person. When filled in, Claude can engage with you on personal topics (family, health, philosophy, goals) with genuine warmth and context instead of generic responses. It's the difference between talking to a stranger and talking to a friend who knows your story.

The template includes files for your biography, family, health, medical history, philosophy, interests, and a communication style guide that shapes how Claude talks to you about personal matters.

## First-Time Setup

### Step 1: Create the Skill Directory

```bash
mkdir -p ~/.claude/skills/personal-context/
```

### Step 2: Copy the Template Files

```bash
# From wherever you downloaded/extracted the templates:
cp *.md ~/.claude/skills/personal-context/
```

### Step 3: Fill in the Templates

This is the fun part. You have two approaches:

#### Option A: Let Claude Do the Heavy Lifting (Recommended)

Instead of filling in every field by hand, dump a bunch of personal context into a Claude Code conversation and let it populate the templates for you.

**What to feed Claude:**
- Old journals, diary entries, personal notes
- Medical records, lab results, medication lists
- A "brain dump" text file where you just talk about yourself stream-of-consciousness
- Your "About Me" from any social profile
- Family photos descriptions, holiday cards, etc.
- Screenshots of your fitness app, health tracker, supplement shelf
- Anything that captures who you are, what you care about, and what your life looks like

**The prompt:**

```
I have a set of personal context templates in ~/.claude/skills/personal-context/.
Read all the template files first, then read the personal documents I'm about
to give you. Extract the relevant information and fill in the correct places in
each template. Keep the structure and HTML comment guidance intact for sections
you can't fill in yet. Remove the HTML comments for sections you do fill in.

Here are my personal documents: [drag files into the conversation, or point
Claude at a folder]
```

Claude will read the templates, read your source material, figure out what goes where, and write out the completed files. Review what it produced, correct anything it got wrong, and you're done.

**Tips for Option A:**
- You don't need everything at once. Start with whatever you have and add more later.
- If Claude misinterprets something, just tell it. It'll fix the file.
- You can do multiple rounds: "Here's my medical stuff" in one session, "Here's my family context" in another.
- The HTML comments (`<!-- -->`) in the templates tell Claude what kind of information goes in each section. Claude will use these as instructions.

#### Option B: Fill Them In Manually

Open each `.md` file in a text editor and replace the placeholder comments with your actual information. The HTML comments (`<!-- -->`) explain what goes in each section. Delete the comments as you fill things in.

```bash
nano ~/.claude/skills/personal-context/biography.md
# or use VS Code, Obsidian, whatever you prefer
```

### Step 4: Register the Skill (Optional but Recommended)

To make Claude automatically invoke this skill when personal topics come up, add trigger keywords to your `CLAUDE.md` or Claude Code settings. In `SKILL.md`, there's a trigger keyword list you can customize with your family member names, doctor names, workplace, etc.

Example addition to your project or global `CLAUDE.md`:
```markdown
## Skills
- When personal topics come up (family, health, philosophy, [spouse name],
  [child name], etc.), read ~/.claude/skills/personal-context/SKILL.md first.
```

### Step 5: Customize the Communication Style

`communication-style.md` controls how Claude talks to you about personal topics. Out of the box, it's set up for warm, genuine conversation - like a close friend, not a customer service bot. Review it and adjust:

- Add phrases you dislike hearing from AI to the "avoid" table
- Configure your name usage preference
- Adjust the tone calibration for different topic types
- Add your personal notes/vault paths if you use Obsidian, Notion, etc.

This file is separate from the others because it's about *how* Claude communicates, not *what* it knows about you.

---

## File Structure

| File | Purpose | Update When |
|------|---------|-------------|
| `SKILL.md` | Skill overview, triggers, usage | Adding new trigger keywords or files |
| `communication-style.md` | How Claude talks to you personally | Adjusting tone, adding disliked phrases |
| `biography.md` | Birth, physical, professional | Job change, major life event |
| `family.md` | Spouse, children, close relationships | Family milestones, new relationships |
| `philosophy.md` | Core beliefs, practices, worldview | Evolving beliefs, new practices |
| `health.md` | Weight, exercise, diet, goals | Health changes, new goals |
| `medical-history.md` | Conditions, meds, providers, history | New diagnoses, med changes, lab results |
| `interests.md` | Media, hobbies, online presence | New interests, changed preferences |

## Updating Information

### Identify the Right File

- Personal details, job, tech setup --> `biography.md`
- How Claude should talk to you --> `communication-style.md`
- Family members, friends --> `family.md`
- Beliefs, philosophical practices --> `philosophy.md`
- Fitness, diet, wellness goals --> `health.md`
- Medications, labs, doctors, conditions --> `medical-history.md`
- Hobbies, media, online communities --> `interests.md`

### Quick Update via Claude

The easiest way to keep things current:

```
Hey Claude, I just got new lab results back. Read my medical-history.md and
add these results in the right place: [paste or attach lab results]
```

Or after a life event:

```
Read my family.md - we just had a baby. [Name], born [date]. Update the file.
```

### Manual Edit

```bash
nano ~/.claude/skills/personal-context/[filename].md
```

- Use markdown headers (##, ###)
- Keep bullet points concise
- Include dates where relevant
- Maintain existing structure

### Don't Forget Trigger Keywords

When you add new names (family members, doctors, workplaces), also add them as trigger keywords in `SKILL.md` so Claude knows to load your personal context when those names come up in conversation.

## Pruning

### When to Prune
- Information is outdated (old weight, former job)
- Details no longer relevant
- File is getting too long (especially `medical-history.md`)
- Privacy concerns

### How to Prune
1. Open the relevant file
2. Remove or update outdated sections
3. Keep core identifying information
4. Archive if needed:
```bash
mkdir -p ~/.claude/skills/personal-context/archive/
cp [file].md archive/[file]-$(date +%Y%m%d).md
```

## Adding New Categories

If you need a new category of personal information:

1. Create a new `.md` file in the skill directory
2. Add the file to the table in `SKILL.md`
3. Add relevant trigger keywords to `SKILL.md`

```bash
touch ~/.claude/skills/personal-context/goals-2026.md
```

## Best Practices

1. **Date important entries** - "As of March 2026"
2. **Keep it scannable** - Bullet points over paragraphs
3. **Update regularly** - After major life events, doctor visits, med changes
4. **Don't over-detail** - Key facts, not diary entries
5. **Review annually** - Prune outdated information
6. **Back up before big changes** -
```bash
cp -r ~/.claude/skills/personal-context/ ~/.claude/skills/personal-context-backup-$(date +%Y%m%d)/
```

## Privacy Note

This information is stored locally in `~/.claude/skills/`. It is:
- Only loaded when the skill is invoked or triggered
- Not automatically shared with Anthropic or anyone else
- Entirely under your control to edit or delete
- Never leave your machine unless you put it in a git repo or shared folder (don't do that)

## Quick Commands

```bash
# List all personal context files
ls -la ~/.claude/skills/personal-context/

# View a specific file
cat ~/.claude/skills/personal-context/family.md

# Edit a file
nano ~/.claude/skills/personal-context/health.md

# Backup everything
cp -r ~/.claude/skills/personal-context/ ~/.claude/skills/personal-context-backup-$(date +%Y%m%d)/
```
