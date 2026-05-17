# 2-minute demo script

Use this when showing the live demo to a prospect, partner, or friend whose feedback you trust. Goal: get them to feel the "oh, that's actually useful" moment in under 120 seconds.

## Before the call

1. Open the live form: [dasecure.github.io/zapqr-lead-demo](https://dasecure.github.io/zapqr-lead-demo/)
2. Open the dashboard in a second tab: [dasecure.github.io/zapqr-lead-demo/dashboard.html](https://dasecure.github.io/zapqr-lead-demo/dashboard.html)
3. Refresh the dashboard so the latest rows load.
4. Close any other tabs. Share the screen. Disable notifications.

## The script

### 0:00 – 0:20 · Frame the problem (don't open the demo yet)

> "I want to show you something I built this week. The problem it solves: inbound contact forms are noisy. A 200-rep enterprise lead lands in the same inbox as a one-line 'just looking.' Most teams handle them the same way — first-come first-served — and the hottest leads end up waiting 24 hours while the rep wades through tire-kickers. By the time someone replies, a faster competitor already booked the demo."

Pause. Let them nod.

### 0:20 – 0:40 · Show the form

Switch to the demo form tab.

> "This is a normal contact form. Looks like every other 'contact us' page. The difference is what happens when someone submits."

Click the **"Hot sample"** button. The form fills in with Sarah Chen, 200 reps, Q3 deadline, budget approved.

> "Imagine this just came in from your website."

Click **Score this lead**.

### 0:40 – 1:10 · The magic moment

Wait the ~5 seconds. The score panel populates: **92 / 100 · HOT**, with rationale and a drafted reply.

> "Five seconds. Claude read the message, scored it 92 out of 100, classified it as a hot lead — and drafted a personalized reply. Not a template. Look at what it said back to her."

Point at the rationale: *"Specific scale, hard deadline, budget confirmed, decision authority implied."*

Read the first line of the drafted reply out loud.

> "It picked up the deadline. It offered concrete time slots. It referenced the team size. That's not a mail-merge."

### 1:10 – 1:30 · Show the contrast

Click **"Cold sample"** (Anna Rivera, "just looking"). Submit.

> "Same workflow, different lead. Watch the score."

The score panel updates: **~12 / 100 · COLD**, with a qualifying reply that asks one good question.

> "Same model, different judgment. The cold lead doesn't get the same energy — it gets one short question to qualify them. That's how a good rep would handle this. The rep just doesn't have to do it manually for every form submission."

### 1:30 – 1:50 · Show the dashboard

Click the **Leads dashboard →** link.

> "Everything lands here. Sorted by score, color-coded, searchable. The rep's morning is now: open this list, work the hot ones first, send the drafted reply with one click after a quick review."

Click any hot lead row. Show the drawer with the full AI reply.

> "Click into a lead, you see the AI's reasoning and the full draft. One button opens it in Gmail with the reply pre-filled — the rep edits a sentence, hits send. The AI doesn't email anyone on its own. The rep stays in the loop."

### 1:50 – 2:00 · The close

> "End to end: 5 seconds per lead, two-tenths of a cent in API costs, and the rep gets back 4-8 hours a week. I built it in a day. Where in your business does this fit?"

**Stop talking.** Let them respond.

## What to do with their reaction

- **"That's cool, what's it cost?"** → "$0.002 per lead in API spend, $0 for n8n self-hosted, $0 for Supabase under 50k rows. Total infra is under $20/month."
- **"Could it [send the reply automatically / pull from our CRM / handle our use case]?"** → "Yes — show me your current setup and I'll have a pilot version for you in a week."
- **"How did you build it?"** → "n8n for the workflow, Claude Sonnet 4.5 for the scoring and reply, Supabase for the database. Source is on GitHub if you want to dig in."
- **"What about [our specific objection]?"** → Acknowledge, ask one clarifying question, don't sell. Note it. Move on.

## What you're trying to learn

You're not selling. You're collecting three things:

1. **Did the demo land?** Did the "oh, that's useful" moment happen?
2. **Where does it fit in their business?** Their answer tells you whether this is a tool, a product, or a service.
3. **What's missing?** The first thing they ask for is the next thing you build.

Three demos × three answers each = nine data points. That's what week one is for.

## After the call

Add one paragraph to a running notes file:

- Who you showed it to
- The moment they reacted (positive or negative)
- The one thing they asked for that you didn't have
- Would they refer one other person to see this?

After three demos, you'll know what to build next without having to guess.
