# BMO

![Co-Lingo BMO Prototype 3](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototype3_Cropped.png?raw=true)

BMO is a desk robot that explains corporate jargon out loud, so a new worker can ask what a phrase meant without leaving the conversation to look it up.

**Domain:** workplace communication in corporate and professional settings.

**Target users:** workers using English as an additional language who are new to a professional environment. Also useful to anyone new to an industry, since jargon is learned on the job rather than studied.

---

## Problem space

> How might we help ESL workers understand corporate jargon in real time, without pulling them out of the conversation?

Corporate language is learned at work, not before it. Terms like KPI, stakeholder, agenda and "circle back" carry a meaning specific to one company, so general English fluency does not cover them.

What makes this a design problem rather than a vocabulary problem is the cost of asking. Our interviews found workers who stayed quiet rather than look incompetent in front of new colleagues. One said that in a group, when they ask a question, suddenly everyone is looking at them. A supervisor we interviewed described people saying yes because they think they understood, even when they did not, which means the confusion never reaches anyone who could fix it.

Looking it up privately does not solve it either. A Round 1 participant put it plainly: they cannot stop, take out their phone, type something, translate it, and then continue working.

---

## Solution

BMO sits on the desk during a meeting or handover. A worker speaks to it, asks what a term means, and gets a spoken answer with the explanation on screen. The conversation carries on around it.

| | |
| --- | --- |
| **Ask out loud** | No typing, no menus, no phone |
| **Answer spoken and shown** | Heard in the moment, readable afterwards |
| **Stays on the desk** | The worker keeps their attention in the room |
| **Friendly face** | Reduces the sense of being assessed while asking |

The face is not decoration. Neeley (2013) found that withdrawal from conversation tracked how fluent people *felt* rather than how fluent they were, and Fung et al. (2025) found learners more engaged with a non-judgmental robot than with a human instructor. Our own participants said the same thing in their own words: one described asking the robot as less scary than asking coworkers, another said people might be uncomfortable asking a person the same question five times.

---

## How BMO is social and mobile

### Social

BMO sits inside a conversation between two people rather than replacing one of them.

- **Conversation and interaction.** The exchange that matters is still worker to colleague. BMO's answer is a step inside it, not the end of it. The worker restates the task in their own words and the two of them confirm they mean the same thing.
- **Articulation work.** That restating is where the real work happens. Meaning gets negotiated between two people rather than handed down by a device, which matters because the same phrase means different things in different workplaces.
- **Mutual learning.** BMO answers out loud at the desk, so the colleague hears which phrase tripped someone up. The newcomer learns the term, the colleague learns which of their shorthand needs unpacking.
- **Presence.** Looking something up on a phone removes you from the room. A desk companion you speak to keeps you in it. This is the clearest thing our testing told us, and it is why we dropped the app.

### Mobile

Mobile here means context of use rather than smartphones.

- **Context-specific and location-specific.** Support is tied to the meeting happening now, in the place where the language is actually used. A dictionary definition of "circle back" is available anywhere. What it means in this team's stand-up is not.
- **Context-aware.** BMO explains the phrase as it was used, not in the abstract. Deepening this is our main future direction.
- **Public/private.** A device on a shared desk makes asking look normal, but the same visibility can expose someone who would rather not be seen asking. Our participants split on this, which is why the earpiece below is on the roadmap rather than decided.

---

## How we got here

**The app, Week 8.** We built a [Figma prototype](https://www.figma.com/make/4cYE3d1leQFpmXht1OIT3T/Create-app-interface?p=f&t=9rGGHJmfjgRlRXkB-0) first: a Duolingo-style language app with corporate vocabulary as the word topics, covering KPIs, deadline, presentation, feedback, agenda, collaborate and stakeholder.

**Why we left it.** The app asked a worker to look away from the conversation to use it. That runs directly against what our research had already told us twice: participants said existing tools work after a meeting but not during one, because everything happens too fast, and they described not wanting to be seen needing help. An app answers the vocabulary question while making the social one worse. A physical helper on the desk keeps the worker present, which is the part the app could not do.

**Prototype 1, Week 8 design exhibit.** ChatGPT as the robot's interface. Users spoke their question aloud and heard an answer back.

**What testing told us.** The robot was doing the job of a translator and little else. It was not following the conversation, so one participant could not work out what to ask it afterwards. In their words, they did not know what they did not know. That gap between the moment a phrase is missed and the moment a person can safely ask about it is what the next version has to close.

---

## Future directions

**From Week 8 testing**

- **Active listening.** BMO follows the conversation, holds the context of how jargon was used, and flags unfamiliar terms as they come up. Workers could also ask it to recap what was said and what a colleague meant.
- **Shorter interactions.** Reduce the time a worker spends with BMO to get an answer, since anything slower than asking a person will not get used.

**From Week 12 tradeshow feedback**

- **Earpiece.** Visitors and tutors said speaking aloud felt like interrupting. For a single worker, an earpiece would let them whisper a question and hear the answer privately.
- **On-screen subtitles.** Several people wanted the spoken answer written on the screen as well.

**Longer term**

- **Multi-language support.** Accept questions in a worker's own language and answer in it.
- **Group facilitation.** Run icebreakers or onboarding sessions for a cohort of new ESL workers rather than supporting one person at a time.
- **A purpose-built interface.** The current build runs on ChatGPT, which was right for a prototype but is not the final interaction.

---

![BMO Poster 2](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/tradeshow/DECO3500%20Team%2005%20BMO%20Poster%202.png)