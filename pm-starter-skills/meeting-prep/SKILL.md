---
name: meeting-prep
description: Prepare for crucial leadership approvals or user research interviews
---

## Purpose

Prepares you for the two most critical types of meetings in a rigid B2B SaaS environment:
1. **Leadership Approvals:** Pitching a Framing or Shaping document for appetite assignment.
2. **User Research Interviews:** Gathering the qualitative data needed to build confidence in a Pitch.

## The Problem This Solves

Walking into a rigid approval meeting without data is a recipe for rejection. Conducting user research without a clear hypothesis wastes time. This skill structures your preparation based on the exact type of meeting, extracting context from your existing `Pitch.md` files or generating interview scripts.

## Usage

```
/meeting-prep [meeting type or person]
```

**Examples:**
- `/meeting-prep Pitch review with CEO`
- `/meeting-prep User research call with Acme Corp`
- `/meeting-prep` (prompts you for the meeting context)

---

## Process Flow

### Phase 1: Determine Meeting Type

Ask: "Is this meeting for (A) Leadership Approval (Pitching) or (B) User Research / Data Gathering?"

---

### Phase 2A: Leadership Approval Prep (Pitching)

**If A:**
1. **Identify the Project:** Which Pitch are we reviewing? (Scan `04-Projects/` for active drafts).
2. **Identify the Gate:** Are we pitching the Framing (for Appetite) or the Shaping (for Build)?
3. **Analyze the Pitch:**
   - Read the relevant sections of `Pitch.md`.
   - **Critique the Data:** "I see your confidence score is Medium. Leadership will likely ask about X. What is your response?"
   - **Check the Story:** "Does the customer story in the Framing clearly demonstrate the pain?"
   - **Identify the Asks:** "What specific Appetite (time/resources) are we asking for?"

4. **Generate Prep Document:**

```markdown
# Meeting Prep: Pitch Review for [Project Name]

**Date:** [Today/Tomorrow]
**Goal:** Secure approval for [Framing/Shaping] and get Appetite assigned.

## 1. The Core Argument (1-Minute Elevator Pitch)
[Synthesized 3-sentence summary of the Frame and why it matters NOW]

## 2. Anticipated Objections & Answers
- **Objection:** "Do we have enough data to prove this is a widespread problem?"
  - **Your Answer:** [Pre-planned response]
- **Objection:** "This looks like a massive rabbit hole."
  - **Your Answer:** [Refer to the Rabbit Holes/Risks section and mitigation plan]
- **Objection:** "What are we giving up to do this?"
  - **Your Answer:** [Pre-planned response regarding priorities]

## 3. The Ask
- We need agreement that the Framing is accurate.
- We need an Appetite assigned (e.g., 6 weeks).

## 4. Key Data Points to Memorize
- [Quantitative metric 1]
- [Qualitative quote 1]
```

---

### Phase 2B: User Research Prep (Data Gathering)

**If B:**
1. **Identify the Hypothesis:** What assumption from which Pitch are we trying to validate?
2. **Identify the Customer:** Who are we talking to? (Check `People/External/` for context on their usage/segment).
3. **Review Past Interactions:** Read recent meeting notes or CRM data if available for this person.

4. **Generate Interview Guide:**

```markdown
# Meeting Prep: User Research with [Customer Name]

**Date:** [Today/Tomorrow]
**Goal:** Validate the hypothesis that [Assumption] and gather data for [Project Name].

## 1. Customer Context
- **Segment:** [e.g., Enterprise Admin]
- **Relevant Usage:** [e.g., Heavy user of feature X]
- **Past Feedback:** [Summary of previous complaints/requests]

## 2. The Hypothesis to Test
[The specific assumption we need to prove or disprove to increase Pitch confidence]

## 3. Interview Script (Non-Leading Questions)

**Opening (Context Setting):**
- "Can you walk me through the last time you tried to do [Task]?"

**Digging into the Problem (The Frame):**
- "When you ran into [Issue], what did you do next?"
- "How much time would you estimate your team spends on workarounds for this?"
- "Can you show me your screen and walk through the process as it exists today?"

**Validating the First Instinct Solution (Careful not to pitch!):**
- "If you could snap your fingers and change one thing about this workflow, what would it be?"
- "We are exploring ways to improve this area. What would absolutely need to be included for a solution to be valuable to you?"

## 4. Required Outcomes
- [ ] Need a specific quote about the pain point.
- [ ] Need to confirm if they would actually use the proposed solution.
- [ ] Need to understand the frequency of the problem.
```

---

### Phase 3: Save & Next Steps

After generating the Prep document:

1. **Save:** Save to `00-Inbox/Meeting_Prep_[Date].md`.
2. **Suggest Link:** Link the prep document in the relevant `Pitch.md` or Person page.
3. **Post-Meeting Reminder:** "Don't forget to run `/process-meetings` after this call to extract the insights and update your confidence score in the Pitch!"

---

## When to Use This Command

**Use `/meeting-prep` when:**
- You have a scheduled review with the deciders (Leadership).
- You are conducting a user interview to gather data for a Pitch.
- You need to pressure-test your arguments before a critical meeting.

**Don't use it for:**
- Routine standups.
- Casual check-ins.
