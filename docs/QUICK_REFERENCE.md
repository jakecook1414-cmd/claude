# Claude Ecosystem: Quick Reference & Templates

Fast reference for commands, prompts, and templates optimized for your workflows.

---

## CLAUDE CODE: Command Reference

### Model Selection Shortcuts

```bash
# For quick tasks (landing page tweaks, small fixes)
claude --model claude-haiku-4-5

# Balanced (default - use for most work)
claude

# For complex multi-file refactoring or architecture decisions
claude --model claude-opus-4-6

# For trading analysis & data pipeline building
claude --model claude-sonnet-4-6
```

### Project Setup (One-Time)

```bash
# Navigate to project
cd ~/kainos-landing-page

# Create .claude/CLAUDE.md
cat > .claude/CLAUDE.md << 'EOF'
# Kainos Labs Landing Page

## Status
- GitHub repo: [link]
- Current blockers: Formspree ID, bottle SVG gold cap, og:image tag

## Key Context
- Domain: kainosbiolabs.com
- Email: jake@kainosbiolabs.com (Google Workspace)
- Waitlist: Mailchimp
- Brand: Deep Navy/Warm Gold/Off-White

## Build & Deploy
```
npm run build
npm run deploy
```

## Key Files
- Landing page: src/index.html
- Brand styles: src/styles/brand.css
- Bottle SVG: src/assets/bottle-monogram.svg
EOF

# Create .claude/settings.json for auto-formatting
cat > .claude/settings.json << 'EOF'
{
  "hooks": [
    {
      "matcher": "Edit|Write",
      "hooks": [
        {
          "type": "command",
          "command": "prettier --write \"$CLAUDE_FILE_PATHS\""
        },
        {
          "type": "command",
          "command": "npx tsc --noEmit \"$CLAUDE_FILE_PATHS\" || true"
        }
      ]
    }
  ]
}
EOF

# Start Claude Code in this project
claude
```

### Common Claude Code Workflows

```bash
# Diagnosis (read-only, no changes)
claude --print "List all Formspree references in the codebase"

# Fix specific issues
claude "Replace all Formspree ID placeholders with [ACTUAL_ID]"

# Add feature
claude "Add og:image meta tag with path to social preview image"

# Multi-file refactor
claude "Add gold top cap to bottle monogram in all SVG files"

# Git workflow
claude "Create a branch called 'landing-page-fixes', commit these changes"

# Inside a session
/model claude-sonnet-4-6    # Switch models mid-session
/add-dir ~/other-project    # Add another project directory
/terminal-setup              # Fix terminal shift+enter issues
/insights                    # Weekly analysis of your patterns
```

### Trading & Analysis with Claude Code

```bash
# Create analysis script
cd ~/trading-analysis
claude "Write a Python script that:
1. Pulls NVDA OHLCV data (last 30 days) from yfinance
2. Calculates RSI(14), MACD(12,26,9), BB(20,2)
3. Identifies support/resistance levels
4. Generates a JSON report with current signals
Save to nvda_analysis.py"

# Backtest a strategy
claude "Create a backtester for my bull flag strategy on NVDA:
- Buy on flag breakout above resistance
- Exit on RSI > 70 or break below flag
- Plot results and return Sharpe ratio"

# Schedule the script
claude "Make this script run daily and save output to ~/trading/daily_brief.json"
```

---

## COWORK: Task Templates

### Email Sequence Drafting

```
"I'm pre-launching a supplement brand called Kainos Deep (sleep & recovery).
Create a 5-email sequence:

1. Teaser: Introduce Kainos (Greek: be made new), hint at brand story
2. Problem: Sleep crisis statistics, impact on health & performance
3. Solution: Deep formula benefits (magnesium, L-glycine, ashwagandha)
4. Scarcity: Limited pre-order (500 units), 30-day deadline
5. CTA: Join waitlist button, urgency

Style: Professional but approachable (CEO tone), faith-driven undertones
Audience: 22-40 year old male entrepreneurs & athletes

Save each as .md in ~/kainos-content/emails/ with subject line in filename.
Example: 1_teaser_be_made_new.md"
```

### Social Media Content Batching

```
"Using my Kainos Deep brand guidelines:
- Color: Deep Navy, Warm Gold, Off-White
- Font: Cormorant Garamond (headlines), DM Sans (body)
- Tone: Inspirational, faith-driven, performance-focused
- Audience: Male entrepreneurs, athletes, health-conscious

Create:
- 10 Instagram captions (200 words max, storytelling)
- 10 TikTok scripts (30 seconds, high-energy)
- 5 LinkedIn posts (professional angle on sleep & performance)

Map to product benefits: deep sleep, recovery, mental clarity, performance edge

Save as:
- instagram_captions.md
- tiktok_scripts.md
- linkedin_posts.md

Save to ~/kainos-content/social/"
```

### Daily Trading Briefing Setup

```
"Create a Python script that runs daily and generates a trading briefing:

1. Pull NVDA data (last 24 hrs, intraday + daily candles)
2. Calculate: RSI, MACD, Bollinger Bands, support/resistance
3. Read ~/trading/current_positions.csv (my open positions)
4. Assess: Risk level, breakeven, profit targets
5. Generate briefing with:
   - Market structure (bull/bear/consolidation)
   - Key levels (support, resistance, pivot)
   - Current position status
   - Risk/reward summary
   - Action items (scale up/down, exit, hold)

Save to ~/trading-analysis/daily_brief_[DATE].md

Set this to run at 8 AM daily. Show me how to schedule it in Cowork."
```

### File Organization Task

```
"I have 6 months of:
- Email drafts (~/Downloads/emails/)
- Trading screenshots (~/Downloads/screenshots/)
- Business documents (~/Documents/chaotic/)
- Research PDFs (~/Downloads/research/)

Organize by:
1. File type (emails → folder, screenshots → folder, etc.)
2. Date (YYYY-MM subdirectories)
3. Rename with descriptive names (avoid duplicates)
4. Remove duplicates
5. Create an INDEX.md summarizing what's where

After cleanup, generate a summary report showing:
- Files organized (count by type)
- Disk space freed
- Structure created"
```

### Research Synthesis

```
"I have 5 files with research on supplement market trends:
- market_size_2025.pdf
- consumer_health_trends.docx
- competitor_analysis.xlsx
- regulatory_overview.md
- retail_distribution_channels.md

Read all 5, synthesize into a structured report:
1. Executive summary (1 page)
2. Market opportunity (size, growth rate, TAM)
3. Consumer trends (top 3 patterns affecting supplement buyers)
4. Competitive landscape (key players, differentiation gaps)
5. Distribution channels (D2C, retail, subscription models)
6. Regulatory considerations (FDA, marketing claims)
7. Recommendations for Kainos Deep positioning

Save as ~/kainos-content/market_research_report.docx (formatted professionally)"
```

### Cold Email Outreach Batch

```
"I'm targeting investment bankers at 10 firms for informational interviews:
- Goldman Sachs
- Morgan Stanley
- JPMorgan
- Bank of America
- Evercore

Create 10 personalized cold emails (1 per banker) that:
1. Reference their recent deal (I'll fill in specific deal names)
2. Explain my IB interest (D1 athlete, Kainos Labs founder, career trajectory)
3. Ask for 20-min coffee chat
4. Keep it concise (150 words max)
5. Professional but personable tone

Template structure:
- Subject line
- Opener (personalized reference)
- Why I'm interested in [Firm]
- Brief intro (athletic background, entrepreneurship, IB interest)
- Ask
- Signature

Save to ~/recruiting/cold_outreach_templates_[FIRM].md

After templates, create a master spreadsheet tracking:
- Firm name
- Banker name
- Sending date
- Follow-up date
- Response status"
```

### Scheduled Task Setup (Trading Analysis)

```
"I want this trading analysis to run automatically every weekday at 8 AM:

1. Check NVDA 5-min, 15-min, 1-hour, daily charts
2. Identify: Support/resistance, RSI extremes, volume anomalies, trend
3. Read my open positions from ~/trading/positions.csv
4. Assess current risk: Unrealized P&L, breakeven, profit targets
5. Generate briefing with:
   - Current market setup (structured, unstructured, trending)
   - Position status (at risk? on target?)
   - Daily action items
   - Watchlist additions

Save to ~/trading/daily_brief_[YYYY-MM-DD].md

This briefing should be ready when I open my laptop at 8 AM."
```

---

## CLAUDE CHAT: Prompt Templates

### Strategy & Decision-Making

**Trading Thesis Development**

```
"I want to build a bull flag strategy on NVDA options. Here's my setup:
- Entry: Breakout above flag resistance on high volume
- Time frame: 2-3 day holds, targeting 5-10% moves
- Risk management: Stop below flag support, max 2% account risk
- Position sizing: Scale entries on confirmation

Walk me through:
1. Is this setup sound (risk/reward perspective)?
2. What are the weaknesses I'm missing?
3. How should I size for IV crush risk?
4. Greeks I should monitor (theta, gamma, vega)?
5. Exit rules (profit taking, stop loss, time-based)"
```

**Kainos Labs Positioning**

```
"Kainos Deep positioning: We're a faith-driven supplement brand targeting male entrepreneurs/athletes who care about deep recovery and sleep quality.

Help me refine:
1. Core value prop (why choose Kainos over Onnit, Athletic Greens, etc.)?
2. Faith-driven angle (how do we authentically integrate this without alienating secular audience)?
3. Marketing tone (CEO-like authority, or down-to-earth coach?)?
4. Key differentiators (formula, sourcing, values, price point)?
5. Go-to-market (D2C only, or retail expansion?"
```

**Career Pivot Questions**

```
"I'm a Finance major targeting IB → PE → eventually running my own fund. I'm also an active founder (Kainos Labs) and trading NVDA options.

Help me craft a 2-3 year roadmap that:
1. Gets me IB offer (recruiting starting now)
2. Builds founder credibility (Kainos pre-launch this spring)
3. Develops investing skills (trading, portfolio management)
4. Maximizes learning rate at each step
5. Doesn't overcommit (still finishing undergrad)"
```

### Writing & Content Refinement

**Email Sequence Feedback**

```
"Here's my first draft of a pre-launch email sequence for Kainos Deep. Give me feedback on:

1. Hook strength (does it grab attention in first 2 lines?)
2. Narrative arc (does the 5-email progression make sense?)
3. Tone consistency (is it authentic and on-brand?)
4. Call-to-action clarity (is it obvious what to do next?)
5. Scarcity/urgency (is it believable or over-the-top?)

[Paste email sequence]

Also suggest specific line edits for the teaser email."
```

**Resume Bullet for IB**

```
"Here's my resume bullet for Kainos Labs (startup experience):

'Founded Kainos Labs, faith-driven supplement brand; Built brand infrastructure
(Google Workspace, Mailchimp automation); Designed landing page & email sequences;
Targeting 500-unit pre-order launch'

Is this:
1. Specific enough (shows execution, not just idea)?
2. Quantified where possible (what metrics stand out to IB recruiters)?
3. Too startup-y or perfectly positioned for IB narrative?
4. Missing any key accomplishments?

Suggest a stronger version that would resonate with a Goldman Sachs interviewer."
```

### Learning & Concept Clarification

**Options Greeks Deep Dive**

```
"I'm trading 2-week NVDA calls. Walk me through:

1. **Theta decay**: My calls lose ~$0.50/day. Is that good or bad at 2 weeks out? How does it accelerate into expiration?
2. **Gamma**: I'm long calls. My gamma is positive. What does that mean in a big move up or down?
3. **Vega**: If IV drops 5 points, do I gain or lose? (I'm net long)
4. **Rho**: Does this matter at 2 weeks? (interest rates)
5. **Delta**: I have 50 delta (0.50). If NVDA moves +$1, I make ~$50 (per contract). Is that right?

Which Greek should I prioritize managing in my 2-week holds?"
```

**Financial Analysis Concepts**

```
"I'm working through DCF models in my Finance coursework. Help me understand:

1. **WACC calculation**: My instructor is calculating it as [formula]. Why do we weight debt & equity this way?
2. **Terminal value**: We're assuming 2.5% perpetual growth. How sensitive is the DCF to this?
3. **MACRS depreciation**: Is this really worth modeling for a 5-year DCF, or should I stick with straight-line?
4. **Bonus depreciation (TCJA 2017)**: When does it apply, and how does it change the tax shield?

Give me the intuition first, then the mechanics."
```

### Feedback & Iteration

**Landing Page Review**

```
"I've built a landing page for Kainos Deep with these sections:
1. Hero (brand story, Deep Navy background, CTA)
2. Problem (sleep stats, impact on performance)
3. Solution (formula benefits)
4. Social proof (3 testimonials)
5. FAQ (5 questions)
6. Footer (email signup, links)

What's missing or broken?
1. Psychology: Does the hero hook sufficiently?
2. UX: Is the CTA clear and easy to find?
3. Copy: Is the writing persuasive or boring?
4. Design: Does it look professional (I'm not a designer)?
5. Conversion: What would increase signups?"
```

---

## Token Optimization: Before/After Examples

### INEFFICIENT (Multiple separate exchanges)

```
User: "Explain theta in options"
Claude: [Explains theta]
Tokens: ~1500

User: "What about gamma?"
Claude: [Explains gamma]
Tokens: ~1500

User: "And vega?"
Claude: [Explains vega]
Tokens: ~1500

Total: 4500 tokens, 3 exchanges
```

### EFFICIENT (Batched in one exchange)

```
User: "In options trading, explain theta, gamma, and vega.
For each, tell me:
1. What it measures
2. How it affects my 2-week NVDA call position
3. How to manage it

Then tell me which Greek matters most for short-dated options."

Claude: [Unified, comprehensive response covering all three with context]
Tokens: ~2000

Total: 2000 tokens, 1 exchange
Savings: 56% tokens, 3x faster
```

---

## Model Selection Decision Tree

```
START: "What's my task?"
│
├─ "Quick question (what is X?, explain Y)"
│  └─ Use: Haiku 4.5 (fast, cheap)
│
├─ "Writing/drafting (email, cover letter, code review)"
│  └─ Use: Sonnet 4.6 (balanced, good quality)
│
├─ "Complex multi-step coding or architecture"
│  └─ Use: Opus 4.6 (best quality, slower)
│
├─ "Trading/financial analysis"
│  └─ Use: Sonnet 4.6 (strong reasoning)
│
└─ "Unsure"
   └─ Use: Sonnet 4.6 (smart default)
```

---

## Cowork Scheduled Task Configuration

### Template: Daily Trading Briefing

```json
{
  "task_name": "Daily Trading Briefing - 8 AM",
  "prompt": "Generate a trading briefing:
    1. Pull NVDA last 24 hrs (5-min, 15-min, 1h, daily)
    2. Calculate RSI(14), MACD, BB(20,2)
    3. Read ~/trading/positions.csv for open positions
    4. Assess: Risk level, P&L, breakeven
    5. Generate briefing with market setup, position status, action items
    Save to ~/trading/daily_brief_[DATE].md",
  "frequency": "Daily",
  "time": "08:00 AM",
  "folder_access": ["~/trading", "~/trading-analysis"],
  "enabled": true
}
```

### Template: Weekly Market Digest

```json
{
  "task_name": "Weekly Market Digest - Friday 5 PM",
  "prompt": "Compile weekly market digest:
    1. Top performing sectors (stocks, crypto, commodities)
    2. NVDA performance & technical setup
    3. Fed news & interest rate implications
    4. VIX level & volatility trends
    5. My portfolio performance summary
    6. Next week's key economic calendar
    Save to ~/trading/weekly_digest_[WEEK].md",
  "frequency": "Weekly",
  "day": "Friday",
  "time": "17:00",
  "folder_access": ["~/trading", "~/Documents"],
  "enabled": true
}
```

---

## Common Mistakes to Avoid

### In Claude Code

- Running long chains without testing: `claude "do this, then that, then this"`
  - **Better:** Break into smaller prompts, test each step
- Ignoring `.claude/CLAUDE.md`: Claude loses context between sessions
  - **Better:** Keep context docs updated; Claude reads automatically
- Not using `--print`: Making changes without reviewing first
  - **Better:** Use `--print` for dry-run, then make changes

### In Cowork

- Vague task descriptions: "Organize my files"
  - **Better:** "Sort ~/Downloads by file type (emails, images, docs), deduplicate, rename"
- Not granting folder access: "I don't want Claude touching my files"
  - **Better:** Grant specific folder access; you control what Cowork can see
- Scheduling without testing: "Set up this complex task" without running it first
  - **Better:** Run task manually once, verify output, then schedule

### In Chat

- Uploading files passively: "Here's a PDF, analyze it"
  - **Better:** Use Cowork for file reading; Chat for strategy/feedback
- Not batching related questions
  - **Better:** Group similar Q's into one message
- Starting from scratch each conversation
  - **Better:** Use Projects to persist context

---

## Quick Wins This Week

1. **5 min:** Create `.claude/CLAUDE.md` in your landing page project
2. **10 min:** Set up `.claude/settings.json` with prettier hook
3. **15 min:** Fix Kainos landing page issues in Claude Code
4. **20 min:** Draft 5-email sequence with Cowork
5. **10 min:** Schedule daily trading briefing with Cowork

**Total time investment: ~1 hour**  
**Monthly time saved: 10+ hours**

---

## Resources & Links

- Claude Code Docs: https://code.claude.com/docs
- Cowork Setup: https://support.claude.com/en/articles/13345190-get-started-with-cowork
- Cloud Scheduled Tasks: https://claude.ai/code/scheduled
- Claude Desktop Download: https://claude.com/download

---

You've got this. Build, trade, recruit, and automate at 10x speed.
