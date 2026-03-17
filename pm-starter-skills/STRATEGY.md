# Strategic Approach: B2B SaaS PM Starter Skills

This package contains customized agent skills designed specifically for a Product Management team operating in a B2B SaaS environment with a rigid approval process for new ideas and project investments.

## The Core Challenges Addressed

We identified three primary pain points for the PM team:
1. **Not enough user research:** Ideas are often pitched without speaking to the actual users who experience the problem.
2. **Not enough data:** Proposals rely on intuition rather than quantitative evidence or solid qualitative feedback.
3. **Low prioritization confidence:** Because of the lack of data, PMs struggle to confidently defend their prioritization decisions during rigid approval gates.

## The Solution: A Data-Driven "Shape Up" Workflow

To solve this, we have customized three core skills to enforce a methodology loosely based on Basecamp's **Shape Up**, demanding evidence and clarity before any code is written.

### 1. `product-brief` (The Pitch Generator)
**The Problem:** PMs were writing PRDs without clearly defining the problem or having the data to prove it mattered.
**The Fix:** We completely replaced the standard PRD generator with a **Pitch Document** generator based on the Shape Up methodology.
- **The "Rigid" Coach:** When a PM runs `/product-brief`, the AI acts as a rigorous thought partner. It will interrogatively ask for the *data* and the *customer story* that proves the status quo is broken (The Frame).
- **Forcing Confidence:** It requires the PM to assign a "Confidence Score" based on the strength of their evidence. If they lack data, the AI notes this as a key risk in the Pitch.
- **Appetite over Estimates:** It forces the PM to define a "First Instinct Solution" that leadership can use to set an "Appetite" (time box), rather than the PM spending weeks on a bloated PRD that might get rejected.

### 2. `project-health` (The Gatekeeper)
**The Problem:** It was hard to see which projects were stalled due to lack of data versus those stuck waiting for leadership approval.
**The Fix:** We modified the project scanner to specifically look for "Data Blockers" and track the project's status within the rigid approval process.
- **Data Dependency Check:** The dashboard now flags projects `🔴 Red` if they are in the Pitch phase but have a "Low" Confidence Score or lack recent user research.
- **Approval Tracking:** It clearly identifies which "Gate" (e.g., Framing Submitted, Shaping Approved) the Pitch is currently stuck at, allowing PMs to force decisions from leadership.

### 3. `meeting-prep` (The Interviewer & The Defender)
**The Problem:** User research calls were unstructured, and leadership review meetings felt like ambushes.
**The Fix:** We split the meeting prep skill into two distinct paths critical for this environment:
- **Path A: User Research (Gathering Data):** Before a customer call, the skill generates a non-leading interview script designed specifically to validate the hypotheses and "Frame" of an active Pitch. It ensures the PM walks away with the necessary quotes and data points to boost their Confidence Score.
- **Path B: Leadership Approval (Pitching):** Before stepping into a rigid approval meeting, the AI reviews the `Pitch.md`, critiques the data, anticipates executive objections (e.g., "This looks like a massive rabbit hole"), and forces the PM to prepare their defense and their specific "Ask" (Appetite).

## Implementation Strategy in Cursor

To deploy this to your PM team using Cursor:

1. **Deploy the Files:** Copy the folders inside `pm-starter-skills/` into the `.claude/skills/` directory of your team's central repository.
   ```bash
   cp -r pm-starter-skills/* .claude/skills/
   ```
2. **The New Normal:** Mandate that all new ideas must begin with `/product-brief`. The AI will naturally enforce the requirement for data and user stories before a Pitch can be drafted.
3. **Weekly Ritual:** Have PMs run `/project-health` every Monday morning. If a project is red due to lack of data, their top priority for the week must be running `/meeting-prep` and conducting user interviews.
4. **The Approval Gate:** Leadership should expect to review the output of the Pitch document. If a PM brings a Pitch with a "Low" confidence score and no supporting data, the system has already warned them it will likely be rejected.

This approach transforms the AI from a mere text generator into a rigorous product coach that demands evidence, perfectly aligning with a rigid B2B SaaS approval culture.
