# Design Requirements

**Project:** Co-Lingo / BMO · **Team:** 05

Items marked **[confirm]** need checking against the final build before submission.

---

## The problem, and what the design has to achieve

A new worker can understand every word of "let's circle back after the QBR and send it by EOD" and still not know what they are supposed to do. The words are English. The meaning belongs to one company, and it is learned on the job.

What makes this a design problem is the cost of asking. Our interviews found people staying quiet rather than looking incompetent in front of new colleagues, and a supervisor who described people saying yes when they had not understood. Looking it up privately does not fix it either, because a participant told us they cannot stop mid-task, take out their phone, type something and then continue.

So the design has to do four things at once:

1. **Explain the phrase and the action it implies**, in the context it was used.
2. **Cost nothing socially to use**, so people ask instead of guessing.
3. **Be faster than asking a person**, or it will not be used at all.
4. **Return the user to the conversation**, rather than becoming the conversation.

Requirements 2 and 4 pull against each other, and that tension runs through everything below. A device that is hidden protects the user but removes the shared, social part. A device that is visible normalises asking but exposes the person asking.

---

## Where these requirements came from

| Source | When | What it contributed |
| --- | --- | --- |
| Round 1 interviews, 6 participants | Week 6 | The jargon reframing, the social cost of asking, the speed constraint, privacy |
| Peer feedback on the proposal | Week 6 | Narrowed scope from language learning to workplace communication |
| Round 2 interviews, 3 participants | Week 8 | Onboarding as the target moment, accuracy and verification as a requirement |
| Prototype 1 testing, 2 participants | Week 8 | Timing, the "laptop in a box" problem, visibility |
| Tutor feedback | Weeks 8 and 9 | Method corrections, build direction |
| Tradeshow feedback | Week 12 | Subtitles, private delivery via earpiece |

---

## Initial requirements, set by Week 8

These were in place before the Week 8 prototype test. Each traces to the evidence above.

### BMO robot

| # | Requirement | Evidence |
| --- | --- | --- |
| R1 | Exist as a physical object in the workplace, not an app on a phone | Round 1: tools that need a phone are too slow to use mid-task |
| R2 | Sit on or near the desk where the conversation happens | Round 1: support must arrive during the conversation, not after |
| R3 | Move to the worker who needs it, on a wheeled base | Proposal: context and location awareness |
| R4 | Carry a tablet as its face and display | Proposal: approachable character with a readable answer |
| R5 | Read as friendly without being childish | Round 1: nothing that signals the user needs remedial help |

### BMO interface

| # | Requirement | Evidence |
| --- | --- | --- |
| R6 | Explain a corporate term in plain English | Round 1 and 2: the barrier is phrasing, not vocabulary |
| R7 | Explain the action implied, not only the definition | Round 1: "I know all the words and still don't know what they expect me to do" |
| R8 | Respond faster than asking a coworker | Round 2: if it is slower than a person, people will skip it |
| R9 | Allow the same question repeatedly without judgement | Round 2: people are uncomfortable asking a person five times |
| R10 | Never announce publicly what someone did not understand | Round 1: "then everybody knows I'm the person who didn't understand" |
| R11 | Signal uncertainty when meaning depends on company context | Round 2: a wrong explanation could make things worse |
| R12 | Point the user to a person for high-stakes instructions | Round 2: the supervisor would not rely on it without verification |
| R13 | Be a tool anyone could use, not one marked for ESL workers | Round 1: "I don't want it to be something only international employees use" |

### Research and testing setup

| # | Requirement | Evidence |
| --- | --- | --- |
| R14 | Simulate a workplace briefing with participant, coworker and supervisor | Needed to observe the social effect, not just comprehension |
| R15 | Use real jargon: QBR, EOD, triage your backlog, Q3 forecast, circle back | Round 2: the barrier is abbreviations and informal instructions |
| R16 | Do not prompt participants to use the robot | To capture the unprompted first instinct |
| R17 | Capture notes on paper during the session | Low friction, no screens in the room |

---

## Revision 1: after Week 8 prototype testing

Testing broke three of the requirements above and added one.

| Requirement | What happened | Change |
| --- | --- | --- |
| **R2** (sit where the conversation happens) | Sitting there was not enough. The robot was not listening, so it was not in the conversation. One participant said they would have got the same result from their own laptop. | **Added R18:** BMO must hold the context of how a phrase was used in this conversation, not give a generic definition. |
| **R3** (move to the worker) | The wheeled base made it heavy and unstable. Weight balance was flagged as unresolved at the stand-up. | Under review. |
| **R8** (faster than a coworker) | Participants asked a person first in both sessions. The robot was a fallback. | Reframed: BMO is a bridge back to the conversation, not the first place to go. |
| **R10** (no public announcement) | Not enough on its own. Participants said the robot's physical presence was itself the exposure. | **Added R19:** the device's size and visibility must not make its use conspicuous. |

Our tutor also corrected the method rather than the product: several evaluation questions were double-barrelled, and the ChatGPT-based build would not hold up as a final interface.

---

## Revision 2: after the Week 9 stand-up

| Requirement | Change | Reason |
| --- | --- | --- |
| **R3** (wheeled base) | **Removed.** BMO stays on the desk or is carried. | The build did not work, and R19 said a large moving object was the wrong direction anyway. |
| **R19** (not conspicuous) | **Implemented.** Body reduced to roughly half the size of Prototype 2. | The clearest single change we made from user evidence. |
| **R18** (hold conversation context) | **Deferred.** | Not achievable in the time left. Kept as the main future direction. |
| Companion phone app | **Removed from scope.** | A second screen pulls the worker out of the conversation, which is the problem we are solving. |

---

## Final requirements, Week 12 build

### BMO robot

1. Cardboard body, roughly half the size of Prototype 2.
2. No wheels. Sits on the desk or is carried by hand.
3. Tablet mounted as the face, showing BMO's expression.
4. Decorated so it reads as a character rather than a box.
5. Stable enough to sit unattended for a full session.

### BMO interface

1. Accept a spoken question from the worker. **[confirm: which API]**
2. Answer out loud. **[confirm: which API]**
3. Explain the term in plain English with the implied action.
4. Show the answer on screen alongside the spoken response. **[confirm: built, or future]**
5. Face designed in Figma. **[confirm: which screens shipped]**

### Research and testing setup

1. Simulated briefing as in R14 to R17.
2. Evaluation questions rewritten with no double-barrelled or leading items.
3. Consent collected before recording or quoting.

---

## Requirements we did not meet

Worth naming rather than dropping, since both came from evidence.

| # | Requirement | Status |
| --- | --- | --- |
| R18 | Hold the context of how a phrase was used in the conversation | Future work. This is the gap Week 8 testing identified and the single most important thing still missing. |
| R10 / R19 | Deliver help privately | Partly met. The device is smaller and less obvious, but it still answers aloud. Week 12 visitors said speaking aloud felt like interrupting. An earpiece is the proposed answer, not built. |
| R11 | Signal uncertainty | Not implemented. Round 2 made this a requirement, and the current build does not do it. |

---

## Materials and tools

### Physical prototype

| Item | Used for |
| --- | --- |
| Cardboard | Body and structure |
| Paint | Finish, so it reads as a designed object |
| Air-dry clay | Facial features and detailing **[confirm]** |
| Puffy material / pom-poms | Arms and legs |
| Tablet | Face and display |
| Wheels | Prototype 2 only, removed in the final build |
| String | Prototype 2 only, to move it by hand |

### Software and services

| Tool | Used for |
| --- | --- |
| Figma | BMO's face, and the earlier app UI |
| Speech API | Spoken input and spoken answers **[confirm exact service]** |
| ChatGPT | Prototype 1 interface at the Week 8 exhibit |
| Claude | Coding assistance |
| GitHub | Repository, wiki and documentation |

### Research

| Item | Used for |
| --- | --- |
| Pen and paper | Notes during test sessions |
| Consent forms | Participant permission before recording or quoting |
| Google Forms | Tradeshow participant notes and evaluation responses |
| Audio recording | Interview transcripts, with consent |

---

**Related pages:** [[Home]] · [[Stand-Ups]] · [[Problem-and-Solution]] · [[Primary user Context research, data collection, analysis and Insights]] · [[Prototype-Access-and-Instructions]]
