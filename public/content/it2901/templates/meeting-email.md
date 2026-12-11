# Meeting email

> **TL;DR**
>
> - One thread per meeting: agenda → summary → follow-up
> - Agenda by 12:00 the day before: Done / Next / Blockers / Questions
> - Material to read: 48 hours before
> - Summary by the end of the next working day: Information / Decisions / Tasks / Needed from Dag

<details class="ai-coach">
<summary>🤖 AI coach prompt: let the AI ask you questions</summary>

Copy this into your AI tool of choice. Check the result before you send it. Never paste personal data or confidential material into the AI.

```
One of us is using this on behalf of our IT2901 group. Accept notes
pasted from several members. We're preparing for a short meeting with
our customer, Dag.
Project: [name, one sentence about it]
From last meeting's summary: [paste, or "first meeting"]

Help us write a short agenda. Act as a coach, not a writer:
- Ask one question at a time, and wait for the answer.
- Ask at most 6 questions. If I say "skip", move on.
- Push back once on vague answers ("worked on the frontend"), then accept.
- Don't suggest answers unless I ask. If I'm stuck, offer 2-3 options
  and let me choose.
- Before treating something as the group's decision, ask:
  "Has the group agreed on this?"

Ask about:
- what we've done since last time, and what we agreed last time
- what we plan to do next
- what's blocking us
- what we need to discuss, and whether each point needs a decision,
  an opinion or an intro
- which question matters most
- whether our plan is on track, at risk or changed
- whether we even need the meeting this week

Then write the agenda as a short email ready to paste, using this format:

Subject: [Project name] Meeting YYYY-MM-DD
Hi, We'd like to meet on Thursday.
Done / Next / Blockers / Questions (most important first, each tagged
decision / opinion / intro)
Plan: on track / at risk / changed (link)
Attached: what to read, and roughly how long it takes (only if
it's sent 48 hours before)

Use our words, and don't add anything we haven't said.

For examples, see https://dagfrode.com/it2901/templates/meeting-email/ (if you can open web pages).
```

For the summary:

```
One of us is using this on behalf of our IT2901 group. Accept notes
pasted from several members.

Help us write a short summary of a meeting with our customer, Dag.
I'll paste the agenda and our notes.

Before you write anything, ask one question at a time about what's
unclear: what was actually decided (and why), what was only discussed,
who follows up on what, and what Dag has promised to do and by when.
Push back once on vague answers, then accept. Don't suggest answers
unless I ask. Before treating something as agreed, ask: "Has the group
agreed on this?"

Then write the summary with these headings:
Information / Decisions / Tasks / Needed from Dag
- Decisions as full sentences, with the reason.
- Tasks: only what was agreed in the meeting, not our internal sprint tasks.
- Needed from Dag: what we need from him, and by when. Flag anything
  that has no date.
Don't invent anything that isn't in our notes.

For examples, see https://dagfrode.com/it2901/templates/meeting-email/ (if you can open web pages).
```

</details>

New to using AI for this? Read my [recommendations for using AI](/work/ai).

One email thread per meeting. The agenda starts the thread. Cancellations, the summary and any follow-up go in as replies in the same thread.

Subject: `[Project name] Meeting YYYY-MM-DD`

## 1. Agenda

Send **by 12:00 the day before**. No agenda by then, and I'll assume you don't need the slot this week. Material you want me to read goes out earlier, **48 hours before**.

Put the most important question first. We have 30 minutes, and the top of the list gets the most time.

```
Subject: [Project name] Meeting YYYY-MM-DD

Hi,

We'd like to meet on Thursday.

Done
- ...

Next
- ...

Blockers
- ...

Questions (most important first)
- ... (decision / opinion / intro)

Plan: on track / at risk / changed (link)

Attached: ... (what to read, and roughly how long it takes)
```

For each question, say what you need from me: a **decision**, an **opinion**, or an **intro** to someone. It helps me prepare and helps us finish on time.

For the plan, say whether you're **on track**, **at risk** or have **changed** it, and link to it.

## 2. Cancellation

Reply in the same thread, as early as possible. One line is enough.

```
We don't need the meeting this week. Next agenda comes as usual.
```

If something unexpected happens on the day, reply in the thread as soon as you can.

## 3. Summary

Reply in the same thread **by the end of the next working day**. Only what we agreed in the meeting. I don't need your internal sprint tasks.

```
Summary

Information
- ...

Decisions
- We decided ... because ...

Tasks
- ... (what we agreed in the meeting, and who follows up)

Needed from Dag
- [what] by [date]
```

Write decisions as full sentences, with the reason. "Mobile-first" is easy to misread in a month. "We go mobile-first, because most users book from their phone" isn't.

If I don't reply, the summary is correct. Things under "Needed from Dag" count as agreed unless I object within two working days.

## Example

```
Subject: [Booking app] Meeting 2027-02-11

Hi,

We'd like to meet on Thursday.

Done
- Finished the login flow and tested it with three users.
- Set up the database for bookings.

Next
- Start on the calendar view.

Blockers
- We're missing test data for real opening hours.

Questions (most important first)
- Should cancelled bookings be visible to other users? (decision)
- Is mobile-first OK, or does it need to work equally well on desktop? (decision)
- Do you know someone who manages bookings today that we could talk to? (intro)

Plan: on track (link)
```

And the summary, as a reply in the same thread:

```
Summary

Information
- Login is done. User tests went well, one issue with error messages.

Decisions
- Cancelled bookings are hidden from other users, to protect privacy.
- We go mobile-first, because most users will book from their phone.

Tasks
- The group fixes the error messages before the next demo.

Needed from Dag
- Test data for opening hours by 2027-02-15.
- Intro to someone who manages bookings by 2027-02-18.
```

Back to: [Templates](./)

---

*Made with the help of AI. The content was planned, decided and reviewed by me.*
