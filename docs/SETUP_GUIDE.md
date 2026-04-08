# Claude Ecosystem Setup Guide: Maximum Efficiency & Token Optimization

A strategic playbook for using Claude Chat, Claude Code, and Cowork together with minimal token waste and maximum productivity for entrepreneurs, traders, and builders.

---

## Executive Overview

You're managing multiple high-velocity workflows:

- **Kainos Labs** pre-launch (landing page, email sequences, brand infrastructure)
- **Active trading** (NVDA options, chart analysis)
- **Finance coursework & IB/PE recruiting prep**
- **Golf trip planning & travel research**

These three tools solve different problems:

| Tool | Best For | Token Efficiency | Productivity | Learning Curve |
|------|----------|------------------|--------------|----------------|
| **Claude Chat** | Thinking, drafting, strategy, decision-making | High | High | None |
| **Claude Code** | Building, coding, file operations, codebase understanding | Medium | Very High | Moderate |
| **Cowork** | Repetitive ops, file processing, scheduled automation | Low per use | Very High | Low |

---

## Part 1: Claude Chat — Your Strategic Brain

### What It Does

Conversational AI in browser/mobile. One question at a time. No code execution, no file system access.

### Token Efficiency Rules

**USE CLAUDE CHAT FOR:**

- Strategy & decision-making (Kainos brand direction, trading thesis, career moves)
- Drafting & iteration (email sequences, blog posts, pitch decks, cover letters)
- Analysis & synthesis (market research, competitor analysis, financial models)
- Learning & explanation (finance concepts, investing frameworks, business fundamentals)
- Creative brainstorming (campaign ideas, product names, messaging)

**AVOID IN CLAUDE CHAT:**

- Uploading files and asking "analyze this" passively—Cowork/Code do this better
- Running long chains of "do this, then that"—use Cowork for multi-step automation
- Repetitive similar questions—batch them or use a Claude Code session instead
- Large file uploads repeatedly—organize them once with Cowork, then reference

### Premium Configuration for Your Workflows

**For Kainos Labs work:**

```
Use Projects (if available) or a dedicated chat thread:
- Title: "Kainos Labs Playbook"
- Pin: Brand guidelines, email sequences, Claude workflow Phase 1 playbook
- Content: Strategy, messaging, positioning, email subject lines, social captions
```

**For Trading & Investing:**

```
Use Projects or persistent thread:
- Title: "Market & Trading Thesis"
- Pin: Current positions, thesis, key technicals, previous analysis
- Content: Chart setups, trade ideas, portfolio decisions, research synthesis
```

**For Finance Career:**

```
Keep a threaded chat:
- Title: "IB/PE Recruiting & Finance Prep"
- Content: Interview questions, resume bullets, behavioral stories
- Reference: Your IB recruiting skill package from past work
```

### Token Optimization Tricks

1. **Batch similar questions together**

   ```
   Instead of: "Explain OI"
   Then: "What about IV?"
   Then: "How does theta work?"

   Do: "Explain OI, IV, and theta in options trading"
   Result: Saves ~30% tokens by reducing overhead
   ```

2. **Use markdown formatting for clarity**

   - Claude processes structured input faster
   - Less repeat clarification needed
   - ~10-15% fewer tokens per exchange

3. **Give context upfront, not in follow-ups**

   ```
   Good: "I'm building a supplement brand landing page in GitHub
   with Cursor. I need to set up Google Workspace email.
   Currently using Mailchimp for the waitlist. What's the next step?"

   Bad: "What's next?" (after not giving context)
   ```

4. **Reference previous work explicitly**

   ```
   Good: "Per the Kainos Labs Phase 1 playbook I shared before..."
   This activates context from conversation history, not re-explaining.
   ```

5. **Use Projects for recurring work**

   - Upload your IB recruiting skill package once
   - Reference it across all recruiting chats
   - Saves re-uploading every time (~500-1000 tokens per upload)

---

## Part 2: Claude Code — Your Terminal Copilot

### What It Does

Agentic coding tool that runs in your terminal, understands your codebase, and helps you code faster by executing routine tasks, explaining complex code, and handling git workflows.

### Setup for Maximum Efficiency

**Installation (if not done):**

```bash
# macOS
brew install claude-code
# Windows (via WSL2) or Linux
# See: code.claude.com/docs

# Authenticate
claude
# Follow browser prompt for OAuth or set ANTHROPIC_API_KEY
```

**Initial Configuration (~30 min one-time investment):**

Create `~/.claude.json` with model preferences. See **`templates/dot-claude/home-claude.json.example`** in this repo (copy to `~/.claude.json` and adjust).

**Per-project setup (do once per project):**

- **`templates/dot-claude/settings.hooks-skiplib.example.json`** — hooks variant with `tsc --skipLibCheck` (copy to `.claude/settings.json` and tune).
- **`templates/dot-claude/CLAUDE.kainos-landing.example.md`** — sample project `CLAUDE.md` for a Kainos-style landing page (copy to `.claude/CLAUDE.md` or use **`CLAUDE.md.example`** for a generic project).

### When to Use Claude Code

**USE FOR:**

- Building Kainos landing page (GitHub, HTML/CSS/JS work)
- Creating trading analysis scripts (Python data processing, charting)
- Setting up automation workflows (file organization, email processing)
- Debugging & refactoring code
- Git workflows (branching, commits, PRs)
- Creating reusable utilities (email templates, data pipelines)

**AVOID:**

- Simple questions that don't need code—use Chat
- One-off small edits—use Chat for the strategy, Claude Code for bulk work

### Token Efficiency in Claude Code

1. **Use `--print` mode for read-only analysis:**

   ```bash
   claude "Analyze my NVDA trade logs for patterns" --print
   # Returns analysis without making changes
   # Costs less and safer for exploration
   ```

2. **Model selection by task complexity:**

   ```bash
   # Quick edits or small tasks
   claude --model claude-haiku-4-5 "add a button to the landing page"

   # Complex multi-file refactoring or architecture
   claude --model claude-opus-4-6 "restructure the project"

   # Default (balanced for most work)
   claude  # Uses Sonnet 4.6 by default
   ```

3. **Add multiple directories for cross-project access:**

   ```bash
   cd ~/kainos-landing-page
   claude --add-dir ~/trading-analysis-scripts
   # Now Claude can reference both projects in a single session
   ```

4. **Reuse sessions for related work:**

   ```bash
   # Start once, handle multiple related tasks
   claude

   # Inside:
   > Fix the og:image issue
   > Now add the gold top cap to the bottle SVG
   > Review the Formspree placeholder and replace it

   # Cost: 1 session vs. 3 separate invocations
   ```

5. **Use hooks to eliminate token waste on formatting:**

   - `prettier` auto-formats code (prevents back-and-forth about formatting)
   - `tsc` catches type errors before review (prevents "add type definitions" exchanges)
   - Result: ~20-30% fewer tokens on revision cycles

### Example: Landing Page Sprint with Claude Code

```bash
cd ~/kainos-landing-page

# Session 1: Diagnosis (~5 min)
claude --print "Show me all Formspree ID references and the bottle SVG structure"
# Takes stock, no changes

# Session 2: Fixes (~10 min)
claude "
1. Replace all Formspree placeholder IDs with the correct ID from Mailchimp
2. Add the gold top cap to the bottle monogram SVGs
3. Add og:image meta tag pointing to our social preview
"

# Inside, Claude will:
# - Find all instances
# - Edit them
# - Run prettier (auto via hook)
# - You review diffs interactively
```

---

## Part 3: Cowork — Your Automation Engine

### What It Does

Cowork is a research preview where you describe an outcome, step away, and come back to finished work—formatted documents, organized files, synthesized research, and more. With scheduled tasks, Claude can complete work for you automatically.

### Setup

**Prerequisites:**

- Claude Desktop app (latest version)
- Pro ($20/mo), Max ($100/mo), or Max 20x ($200/mo) subscription
- macOS or Windows (Windows support: Cowork now available on Windows)

**One-time setup (10 min):**

1. Open Claude Desktop app
2. Click "Cowork" tab at the top (next to "Chat")
3. Grant folder access (you control which folders in settings)
4. Test with a simple task: "Organize my Downloads folder by file type"

### When to Use Cowork

**USE FOR:**

- Batch file organization (screenshots, downloads, project files)
- Repetitive document processing (expenses, receipts, research compilation)
- Data extraction & synthesis (pull data from multiple files into one report)
- Email drafting at scale (batch outreach, newsletter templates)
- Scheduled recurring tasks (daily briefing, weekly reports)
- Content compilation (research synthesis, competitive analysis reports)

**AVOID:**

- One-off questions—use Chat
- Coding—use Claude Code
- Real-time interactive work—Chat is better for iteration

### Kainos Labs: Your First Cowork Tasks

**Task 1: Email Sequence Drafting**

```
"I'm building a pre-launch email sequence for Kainos Deep supplement.
Create a 5-email sequence:
1. Teaser (brand intro, mystery of Kainos)
2. Problem (sleep quality crisis stat)
3. Solution (Deep formula benefits)
4. Scarcity (pre-order deadline)
5. CTA (join waitlist)

Save each as .md file in ~/kainos-content/emails/"
```

- Hands off, comes back with 5 polished drafts
- Cost: 1 Cowork session vs. 5 back-and-forth Chat exchanges

**Task 2: Social Media Caption Batching**

```
"Using my Kainos Labs brand guidelines and the email sequence you just drafted,
create 10 Instagram captions (200 words max each) and 10 TikTok scripts (30 sec each)
that map to the 5-email narrative.

Save as Instagram_captions.md and TikTok_scripts.md in ~/kainos-content/social/"
```

**Task 3: Scheduled Daily Task (set once, runs forever)**

```
"Every day at 9 AM, download the latest NVDA data,
run technical analysis (RSI, MACD, support/resistance),
and save a daily briefing to ~/trading-analysis/daily_brief.md"
```

- Requires Cowork + Claude Code integration
- Runs even if your desktop is sleeping (if you use cloud scheduled tasks at claude.ai/code/scheduled)

### Token Efficiency with Cowork

1. **Batch similar tasks in one Cowork session**

2. **Let it run unattended**

   - Cowork operates independently; you don't pay per message
   - Chat requires active exchange (higher token cost per task)

3. **Use for synthesis, not generation**

   ```
   Good: "Read these 5 research files and create a summary report"
   Cowork excels here (reads all files, synthesizes)

   Weak: "Write a 10-page business plan from scratch"
   Chat is better (iterative, collaborative refinement)
   ```

### Scheduled Tasks: The Productivity Multiplier

Cowork scheduled tasks let you schedule any task you'd normally run manually, and have Claude execute it automatically on the frequency you choose.

**Setup a scheduled task:**

1. In Cowork, complete a task manually (e.g., "Organize my downloads weekly")
2. Once working, click "Schedule this task"
3. Choose frequency (daily, weekly, custom)
4. Cowork runs it on schedule (as long as your desktop is on)

**For reliable cloud scheduling (runs even if desktop is off):**

- Go to claude.ai/code/scheduled
- Cloud scheduled tasks run on Anthropic's cloud infrastructure and don't depend on your local machine being awake
- Great for: Daily briefings, weekly reports, email processing

**Example: Your Trading Morning Routine**

```
Schedule this Cowork task for 8 AM daily:

"Check NVDA 5-min, 15-min, 1-hour, daily charts.
Identify key support/resistance, RSI extremes, volume patterns.
Pull last 24 hrs of your trades from ~/trading/positions.csv.
Create a daily briefing with:
- Market setup
- Your current position status
- Risk assessment
- Action items

Save to ~/trading-analysis/daily_brief_$(date).md"
```

- Every morning, open the app and your analysis is done
- Saves 20 min/day × 5 days = 100 min/week

---

## Part 4: Integration Strategy — Your Multi-Tool Workflow

### The Sweet Spot: When to Use Each Tool

**Scenario 1: Building Kainos Landing Page**

1. **Chat (strategy):** Discuss approach, design decisions, brand positioning
   - "Should we include a FAQ or keep it minimal?"
   - "How should we structure the email signup flow?"

2. **Claude Code (implementation):** Handle GitHub, HTML/CSS/JS fixes
   - `claude "Fix the og:image and Formspree issues from the list"`
   - Session-based, iterative refinement

3. **Cowork (content production):** Batch email sequences, social media captions
   - Queue up 5 emails + 10 social posts in one task
   - Comes back with polished, on-brand content

**Workflow:** Chat → Code → Cowork → Review

---

**Scenario 2: Trading & Technical Analysis**

1. **Chat (thesis):** Develop your trading thesis
   - "NVDA is forming a bull flag on the daily. Here's my conviction level. Should I scale into calls?"
   - "Walk me through RSI, IV, and theta on a 2-week ATM strangle"

2. **Claude Code (automation):** Build data pipelines and analysis scripts
   - `claude "Create a Python script to pull NVDA OHLCV data and calculate RSI/MACD"`
   - Session-based refinement and debugging

3. **Cowork (reporting):** Scheduled daily briefing
   - Market setup, current positions, action items
   - Runs every morning at 8 AM

**Workflow:** Chat → Code → Schedule in Cowork

---

**Scenario 3: IB/PE Recruiting Prep**

1. **Chat (practice):** Behavioral interview prep, resume feedback
   - "Walk me through 'why finance?' using my D1 athletic background and Kainos Labs pivot"
   - "Give feedback on this behavioral story for 'Tell me about a failure'"

2. **Claude Code (toolkit building):** Organize your recruiting resources
   - Technical reference docs, behavioral story bank, company notes

3. **Cowork (batch outreach):** When you're cold-emailing bankers
   - "Create 20 personalized cold outreach emails using my template, targeting [firms], referencing their recent deals"

**Workflow:** Chat → Code (once) → Cowork (on demand)

---

### The Three-Tool Productivity Loop

```
┌─────────────────────────────────────────────────────────────┐
│                    MONTHLY PLANNING                         │
│  Chat: Strategy, goal-setting, decision-making              │
│  "What are the 3 key wins for Kainos this month?"           │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│              WEEKLY SPRINTS & BUILDS                        │
│  Claude Code: Implement features, fix issues                │
│  `claude "Resolve these 3 landing page issues"`             │
└──────────────┬──────────────────────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│           DAILY EXECUTION & AUTOMATION                      │
│  Cowork scheduled tasks: Run in background                  │
│  "Organize files, brief market updates, compile metrics"    │
└─────────────────────────────────────────────────────────────┘
```

---

## Part 5: Concrete Setup Checklist (This Week)

### Day 1: Chat Setup (30 min)

- [ ] Create a Claude Projects workspace for "Kainos Labs Playbook" (if available)
- [ ] Pin: Brand guidelines, email sequences, Phase 1 playbook
- [ ] Create a threaded chat for "Trading Thesis & Analysis"
- [ ] Pin: Your current trading positions, key technicals, thesis framework

### Day 2: Claude Code Setup (45 min)

- [ ] Install Claude Code (`brew install claude-code` or equivalent)
- [ ] Authenticate (OAuth or API key)
- [ ] Navigate to `~/kainos-landing-page` directory
- [ ] Create `.claude.json` in home directory with model preferences
- [ ] Create `.claude/settings.json` with hooks for prettier + TypeScript checking
- [ ] Create `.claude/CLAUDE.md` with project context
- [ ] Test: `claude --print "Show me the current landing page structure"`

### Day 3: Cowork Setup & First Task (1 hour)

- [ ] Download Claude Desktop if not done
- [ ] Open Cowork tab, grant folder access
- [ ] Test with small task: "Organize my Downloads into categories"
- [ ] Create first real task: "Draft the 5-email pre-launch sequence for Kainos Deep"
- [ ] Review output, iterate if needed

### Day 4: Automation & Scheduling (1 hour)

- [ ] Set up a scheduled Cowork task for "Daily trading briefing" at 8 AM
- [ ] Alternatively, explore claude.ai/code/scheduled for cloud-based scheduling
- [ ] Create a template for weekly market analysis

---

## Part 6: Token Budget & Cost Optimization

### Monthly Budget Estimate (Pro Plan: $20)

**Claude Chat:**

- Daily: 2-3 interactions × 2000 tokens avg = ~6K tokens/day
- Monthly (20 work days): ~120K tokens
- Cost: Included in Pro

**Claude Code:**

- ~3-4 sessions/week × 5K tokens avg = ~20K tokens/week
- Monthly: ~80K tokens (spread across multiple sessions)
- Cost: Included in Pro (but scales with usage)

**Cowork:**

- 2-3 scheduled tasks/week × 10K tokens each = ~30K tokens/week
- Monthly: ~120K tokens
- Cost: Included in Pro (but research preview, may change)

**Total: ~320K tokens/month**

### Token Savings Strategies

| Strategy | Savings | Implementation |
|----------|---------|----------------|
| Batch Chat questions | 20-30% | Ask 5 things at once, not separately |
| Use `--print` in Claude Code | 15% | Dry-run before committing changes |
| Reuse Claude Code sessions | 25% | Do multiple tasks in one session |
| Schedule Cowork tasks | 40% | Runs once, not repeated manually |
| Use Models efficiently | 10-20% | Haiku for simple, Opus for complex |
| Reference previous work | 15% | "Per my earlier context..." vs. re-explaining |

**Net impact:** 30-40% token reduction with same productivity

---

## Part 7: Advanced Workflows (Month 2+)

### Multi-Agent Automation with Claude Code

Once you're comfortable, set up subagents in Claude Code:

```bash
# Create a CLI workflow that coordinates multiple tasks
claude "Create a subagent that:
1. Monitors email for Kainos waitlist signups
2. Logs them to a CSV
3. Runs weekly segmentation analysis
4. Generates outreach batches for different segments"
```

### MCP Servers in Claude Code

If using Claude Code with MCP (Model Context Protocol) servers, connect to:

- Gmail (email automation)
- Google Calendar (scheduling)
- GitHub (direct repo management)
- Slack (team coordination)

### Cowork + Claude Code Pipelines

Chain together:

```
Cowork (schedule): Extract trading data daily
→ Claude Code (automate): Analyze, backtest, generate signals
→ Cowork (schedule): Send daily briefing email
```

---

## Part 8: Troubleshooting & Quick Reference

### Claude Code Issues

**Issue:** "Claude Code command not found"

- **Fix:** Reinstall using official docs at code.claude.com/docs

**Issue:** Hooks aren't running (prettier not auto-formatting)

- **Fix:** Ensure `.claude/settings.json` is in project root, not subdirectory
- Check file permissions: `chmod 644 .claude/settings.json`

**Issue:** Context window getting full

- **Fix:** Start a new session with `claude --clear-history`
- Use `--add-dir` to focus scope: `claude --add-dir ~/specific-project`

### Cowork Issues

**Issue:** "Cowork is not available"

- **Fix:** Ensure you're on paid plan (Pro+), Claude Desktop updated to latest

**Issue:** Scheduled tasks aren't running

- **Fix:** Your desktop must be on. For reliable scheduling, use `claude.ai/code/scheduled` instead

**Issue:** Permission denied errors

- **Fix:** In Cowork settings, explicitly grant folder access under "Permissions"

### General Optimization

**If responses feel slow:**

- Claude Code: Use Haiku model for quick tasks
- Chat: Check if you have 100+ messages in thread (start fresh thread)
- Cowork: Ensure task description is specific (vague = more iterations)

---

## Quick Command Reference

```bash
# CLAUDE CODE

# Start session with specific model
claude --model claude-opus-4-6

# Dry-run analysis (read-only)
claude --print "Analyze my code for performance issues"

# Add multiple directories
claude --add-dir ~/trading-scripts --add-dir ~/kainos-code

# Switch models mid-session
/model claude-sonnet-4-6

# View recent insights
/insights

# COWORK (in desktop app)

# Start a task
"Organize my downloads"

# Schedule a task
(right-click recent task → Schedule)

# Set frequency
Daily / Weekly / Custom

# View execution history
(Check sidebar under "Scheduled")

# CLAUDE CHAT

# Reference a project
"Per the Kainos Labs playbook..."

# Batch questions
"Explain RSI, MACD, and Bollinger Bands in trading"

# Request code review without execution
"Review this Python script for bugs, don't run it"
```

---

## Your First Week: Action Plan

**Monday:** Set up Chat workspaces (Kainos, Trading, IB/PE)  
**Tuesday:** Install & configure Claude Code, build `.claude/settings.json`  
**Wednesday:** Fix landing page issues with Claude Code session  
**Thursday:** Draft email sequences with Cowork  
**Friday:** Set up first scheduled daily trading briefing  
**Weekend:** Review, iterate, and plan week 2

---

## Success Metrics

Track these to know if you're optimizing correctly:

- **Time saved per week:** 10+ hours (if batch automation working)
- **Token efficiency:** 25-30% improvement (if batching/scheduling)
- **Kainos progress:** Landing page live, email sequence drafted
- **Trading efficiency:** Daily briefing automated, decision time cut by 50%
- **Career prep:** 20+ cold outreach emails drafted, interviews scheduled

---

## Final Notes

1. **Start simple:** Master Chat first, then Code, then Cowork
2. **Iterate quickly:** Set up, use, optimize, repeat
3. **Measure & adjust:** Run `/insights` in Claude Code weekly to see patterns
4. **Respect context:** Claude Code is most powerful when you understand your codebase fully
5. **Schedule everything:** Cowork's scheduled tasks are your 10x lever (set once, benefits forever)

The combo of Chat (thinking) → Code (building) → Cowork (automation) is how high-velocity founders operate at 10x efficiency.

---

## Resources

- Claude Chat: https://claude.ai
- Claude Code Docs: https://code.claude.com/docs
- Claude Desktop (Cowork): https://claude.com/download
- Cloud Scheduled Tasks: https://claude.ai/code/scheduled
- Support: https://support.claude.com

---

Good luck on the Kainos Labs launch, trading work, and IB/PE recruiting sprint. You've got the tools—now go build.
