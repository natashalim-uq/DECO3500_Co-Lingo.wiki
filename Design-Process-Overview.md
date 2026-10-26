# Design Process Overview

**Co-Lingo / BMO · DECO3500 Social and Mobile Computing · Team 05 · Semester 2, 2026**

## Team Details

| | |
| --- | --- |
| **Project Title** | #13 Language Learning for Work Proficiency |
| **Team Name** | Co-Lingo |
| **GitHub** | https://github.com/natashalim-uq/DECO3500_Co-Lingo |

## Member Information

| Name | Student ID | Email | Program of Study |
| --- | --- | --- | --- |
| Natasha Lim | 47234855 | natashalim0403@gmail.com<br>natasha.lim1@student.uq.edu.au | Bachelors of IT (User Experience Design) |
| Ameera Khaira Tawfiqa | 49847062 | ameeraknazih@gmail.com<br>a.tawfiqa@student.uq.edu.au | Bachelors of IT (User Experience Design) |
| Nayla Pramita Dewanti | 48218656 | nayladewanti.edu@gmail.com<br>s4821865@uq.edu.au | Bachelors of Computer Science |
| Yajie Han (Isabelle) | 49500947 | yajiehan7@gmail.com<br>s4950094@uq.edu.au | Bachelors of IT (Software Design) |
| Trent Ng | 49651072 | trentng2003au@gmail.com<br>trent.ng@student.uq.edu.au | Bachelors of IT (User Experience Design) |

---

## Project links

| Item | Link |
| --- | --- |
| Poster and promotional material | [Posters](https://github.com/natashalim-uq/DECO3500_Co-Lingo/wiki/Posters) |
| Prototype and access instructions | [Prototype Access and Instructions](https://github.com/natashalim-uq/DECO3500_Co-Lingo/wiki/Prototype-Access-and-Instructions) |
| Project wiki | [Co-Lingo wiki](https://github.com/natashalim-uq/DECO3500_Co-Lingo/wiki) |
| Repository | [DECO3500_Co-Lingo](https://github.com/natashalim-uq/DECO3500_Co-Lingo) |

---

## Summary

A new employee can understand every word of "let's circle back after the QBR and send it by EOD" and still not know what they are expected to do. The words are ordinary English. The meaning belongs to one company, and it is learned on the job rather than studied beforehand. Our interviews found that the barrier is not vocabulary but the cost of asking: people stay quiet rather than look incompetent in front of new colleagues, and a supervisor we interviewed described people saying yes when they had not understood.

Co-Lingo addresses this with BMO, a desk-sized robot that explains corporate jargon in plain language during the conversation itself. A worker speaks to it and hears an answer covering both the meaning and the action implied, which keeps them in the room rather than sending them to a phone. We arrived at this through a domain pivot in Week 4, three rounds of research with eleven participants, two competing prototypes in Week 8, and a Week 12 tradeshow.

---

## Process

### Choosing a domain, and abandoning it (Weeks 2 to 4)

Our first domain was smart dressing with AI for music events: AI shortlists clothes for an event, each user styles part of an outfit, and people vote on the result. Our tutor's assessment was that this was mobile but not social. Voting on a finished outfit is not collaboration, because nobody has to negotiate anything with anyone, so awareness, coordination, articulation work and mutual learning were all absent.

![The domain we chose in Week 2](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Week2_Domain.png)

*Figure 1. The domain we chose in Week 2 and abandoned in Week 4.*

We generated alternatives for a week, several of which satisfied the social criteria on paper. None fixed the problem underneath, which was that we had no evidence anyone needed the product. In Week 4 we pivoted to our second-preference domain, language learning for work proficiency, and changed how we researched: using the literature to define the problem first rather than to justify a concept we already had.

### Framing the problem (Weeks 4 to 7)

Three sources narrowed the new domain. Bachman and Clark (1987) argue that a proficiency score does not capture someone's ability to communicate in a real situation, which told us a worker who passed their English requirement can still be stuck. Roberts (2010) describes migrant workers facing a double socialisation, learning the language and separately learning the workplace's own discourse. Fung et al. (2025) found learners more engaged with a non-judgmental robot than with a human instructor, supporting the idea that a machine can be easier to ask than a person.

Feedback reshaped who we thought the technology was for. Our tutor offered an alternative framing in which the coworker, not the learner, is the one being supported, pointing out that framing a tool around the learner places them in a deficit position. Peers were blunter: at least four groups asked whether we were helping people learn a language or helping them communicate at work, a question we could not answer cleanly. One challenged the premise directly, arguing that native speakers new to an industry do not know the jargon either. That initially read as an objection but strengthened the concept, because it let us frame BMO around newcomers generally rather than ESL workers specifically.

Our first round of interviews covered six participants, three using English as an additional language and three supporting colleagues through a language barrier. The finding we had not anticipated was how consistently participants rejected being singled out, with two saying independently that they would not want a tool identified with international employees. Grudin (1994) sharpened this further: a tool that forces a newcomer to leave the discussion may increase their participation burden rather than reduce it.

### Two prototypes, one problem (Week 8)

We built both candidate directions rather than arguing about them. The first was an interactive Figma app modelled on Duolingo, with corporate terms such as KPI, deadline, agenda and stakeholder in place of everyday vocabulary.

| | |
| --- | --- |
| ![Low-fidelity sketch of the mobile app](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/design/low-fidelity/Low-Fid%20Prototype%201%20of%202.png) | ![Week 8 Figma app](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Home.png) |

*Figure 2. Left: low-fidelity sketch of the mobile app. Right: the Week 8 Figma app, kept as an explored alternative rather than the final product.*

The second was a cardboard robot with a tablet face, using ChatGPT as a stand-in explanation interface. Houde and Hill (1997) make this defensible: a prototype's role, look and feel, and implementation can be tested at different levels of fidelity, and what we needed to test was BMO's role in an exchange.

| | |
| --- | --- |
| ![Prototype 1 sketch](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototype1_Sketch.png) | ![Prototype 1 build](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype1_Full.jpeg) |

*Figure 3. Left: Prototype 1 sketch. Right: Prototype 1, the build that participants actually tested in Week 8.*

We dropped the app, not because it was unusable but because its format competed with the interaction it was meant to support. To use it mid-meeting, a worker would have to look away, find the phrase and then catch up. Our interviews had already said this: one participant told us they cannot stop, take out their phone, type something, translate it and then continue working. This was a reasoned design judgment supported by interview themes, not a controlled comparison between the two prototypes.

### Evaluation and the second pivot (Week 9)

Testing Prototype 1 produced the criticism that mattered most. Our tutor observed that the setup was still just a chat interface, and a participant could not formulate a question after the briefing because the meeting moved too fast. In their words, they did not know what they did not know. Another said there was no benefit to the robot being there, because they would have looked it up privately instead, and that saves embarrassment.

The design question changed from whether BMO could define a phrase to whether it could help people keep a shared understanding without breaking the flow of the conversation. We kept the awkward evidence rather than discarding it: in both sessions, participants asked a colleague before they asked the robot.

### Refining the artefact (Weeks 10 to 11)

We halved the size of the robot and removed its wheels, for two separate reasons worth keeping apart. The build did not work, because the wheeled base made it heavy and unstable. More importantly, participants said they would use it more if it were less conspicuous, and that they did not want to be seen depending on it. The second reason decided the final form.

| | |
| --- | --- |
| ![The earlier wheeled build](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototoype2_FrontNoScreen.png) | ![Sketch of the final BMO](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototype3_Sketch.png) |

*Figure 4. Left: the earlier wheeled build. Right: the sketch of the final BMO, smaller and without wheels.*

We also painted BMO and gave it a friendly screen face, responding to interviewees' fear of appearing incompetent. This is a design hypothesis rather than a measured result, and a conspicuous robot could equally draw attention to the person using it.

### Tradeshow (Week 12)

Visitors and tutors raised four directions for the next version: a private earpiece, since spoken replies may interrupt a group discussion; on-screen subtitles as another way to follow an answer; multilingual input and response; and a facilitator mode for group onboarding.

![BMO at the tradeshow](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_Cropped.png)

*Figure 5. BMO at the tradeshow with its screen face and poster materials.*

The most useful insight was that our pivot did not remove every interruption. A phone app diverts visual attention; a speaking robot diverts conversational attention. The design question became not only how quickly BMO answers, but who hears the answer, when it arrives, and whether the original conversation can continue.

### Limitations

Our evidence is formative rather than representative. Eleven participants across three rounds is a small sample, and neither Prototype 1 tester was an ESL worker in a real workplace. Round 2 participants were supporters rather than learners, so their account of how a newcomer feels is secondhand. Several of our early evaluation questions were double-barrelled, which our tutor flagged and we corrected. Time and noise constraints meant we ran no measured testing at the tradeshow, so nothing here establishes an increase in comprehension, confidence or workplace inclusion.

Two requirements that came from evidence were not met. BMO does not yet follow the conversation to hold context, which is the gap Week 8 testing identified, and it does not yet offer a private channel, which both our interviews and the tradeshow asked for.

---

## Who did what

The project was a collective team effort, with every member contributing to research and to the interviews that shaped the design. Individual areas of focus were as follows.

| Member | Focus areas |
| --- | --- |
| Natasha Lim | Team lead; overall documentation; physical prototype; interviews; sketches |
| Ameera Khaira Tawfiqa | GitHub documentation; GitHub wiki; interviews; sketches |
| Nayla Pramita Dewanti | BMO GitHub documentation; interface prototype; interviews |
| Yajie Han (Isabelle) | App prototype; GitHub wiki; interviews; data analysis; sketches |
| Trent Ng | Interviews; posters; data analysis; physical prototype |

---

# Ethical Considerations

**Scope reviewed:** final, robot-interface-focused concept.

> ***Our ethical position:*** *A workplace language-support tool should make it easier to understand and participate in conversations without turning someone's uncertainty into workplace surveillance, stigma or an excuse for colleagues to stop helping. This section assesses both the potential benefits and the remaining risks. It is a design analysis, not evidence that every mitigation has been implemented or tested.*

## 1. Framework: Ethical Disclaimer Canvas

We structure this review around the five prompts of the [Ethical Disclaimer Canvas](https://www.ethicsfordesigners.com/ethical-disclaimer) (Ethics for Designers): (1) context, (2) stakeholders, (3) intentions, (4) potentially unethical situations, and (5) responsibilities. The canvas prompts designers to consider risks from different stakeholders' positions and decide which consequences they can reasonably take responsibility for. The following is our application of those prompts to Co-Lingo. We do not claim to have completed a stakeholder workshop using the canvas.

### Context and intentions

BMO is a proposed workplace companion presented through a physical robot's own interface. Its focused task is to explain unfamiliar corporate jargon in plain English, using context where available. For example, "circle back" can be explained as "return to this topic later with an update". The latest team direction does not include a separate phone application or a meeting note-taking and to-do-list feature. Earlier versions exploring these capabilities are documented as design iterations, not as current functionality.

The aim is not to assess language proficiency or substitute for a colleague. It is to help an employee understand a term and continue the human conversation. Questions about the final build's input method, any microphone activation and data handling must be verified against the running prototype.

### Stakeholder perspectives

| Stakeholder | Potential benefit | Potential concern or unequal impact |
| --- | --- | --- |
| New employees, graduates and people using English as an additional language | More confident interpretation of unfamiliar workplace terms | Being labelled less capable; publicly exposing what they do not know |
| Coworkers and mentors | Shared understanding; less repetitive clarification | Being encouraged to send colleagues to the robot instead of communicating clearly |
| Supervisors and employers | Smoother onboarding and fewer misunderstandings | A temptation to monitor questions, infer competence, or impose use |
| Meeting participants and bystanders | Clearer communication, if used appropriately | Being listened to or recorded without meaningful consent |
| Designers and prototype testers | Evidence about real needs and responsible interaction design | Misrepresentation or publication of identifiable interview or test data |

## 2. Ethical tensions, design responses and remaining gaps

| ID and risk | Evidence or plausible scenario | Our design response | Remaining verification |
| --- | --- | --- | --- |
| **E01 · Privacy and consent**<br>Privacy vs contextual awareness. A robot in a workplace could capture speech from people who did not choose to interact. | Early prototype feedback requested more context-sensitive support, while interview summaries raised concerns about recording and management visibility. | Prefer deliberate, visible activation; explain exactly when microphones operate; avoid recording or storing whole meetings for a simple jargon explanation. | Not verified: whether the final implementation listens continuously, processes audio externally, logs requests, or retains transcripts. |
| **E02 · Dignity and stigma**<br>Inclusion vs unwanted exposure. Using the tool might publicly identify a newcomer as confused. | The Round 1 synthesis records concerns about asking publicly or having a robot announce a misunderstanding. | Keep the language and character friendly but not childish; use neutral wording such as "What does this phrase mean?"; make the interface a resource anyone can use. | Test whether the robot's visibility and any spoken responses make participants uncomfortable. |
| **E03 · Accuracy and harm**<br>Efficiency vs reliability. A confident but incorrect explanation might change how someone carries out a task. | The Round 2 summary highlights concern about incorrect translations or misinterpreted instructions. | Explain the phrase and its likely intention rather than a universal definition; show uncertainty when meaning depends on context; encourage users to confirm consequential instructions with a person. | Verify output accuracy across industries and ambiguous terms; document the limitations of generated content. |
| **E04 · Power imbalance**<br>Employee autonomy vs employer control. Company-owned technology might be mistaken for a performance-monitoring system. | Participants described concern that managers could infer language ability from support requests. | Treat use as voluntary; introduce no proficiency scores, ranking or manager-facing dashboards; separate any necessary diagnostics from identifiable user requests. | An actual deployment would need a written ownership, access-control and retention policy. |
| **E05 · Cultural representation**<br>Simplicity vs nuance. One plain-English explanation might flatten cultural, occupational or Australian expressions into an inaccurate rule. | Interview notes distinguish understanding individual words from understanding the social meaning of an expression. | Use neutral, non-stereotyping examples; acknowledge different meanings across teams and countries; provide alternative phrasings where feasible. | Test examples with newcomers from different backgrounds; avoid claiming universality from a small sample. |
| **E06 · Human relationships**<br>Convenience vs connection. Colleagues might stop explaining and tell someone to "ask BMO". | Early prototype feedback shows some people instinctively ask coworkers first; the research summary also values coworker support. | Design the robot as a conversation aid rather than the conversation partner of last resort. The two-person demonstration should end with colleagues talking to each other. | Observe whether using the tool changes who explains what during authentic interactions. |
| **E07 · Accessibility**<br>Ease for some vs exclusion of others. Audio-only, small text or complex interaction may exclude certain participants. | The user population and noisy workplace settings create varying interaction needs. | Aim for legible text, simple language, touch-friendly controls, clear status feedback and alternatives to speech-only access. | Test readability, hearing and vision accessibility, and use in noisy environments. Do not claim compliance without testing. |

## 3. Data lifecycle and informed participation

The minimal-data design goal matters because corporate jargon does not require permanent meeting records. However, a stated design goal is not a verified technical guarantee. We should also document the following:

- **Input.** Is the term typed, selected, spoken or inferred from nearby speech? Who activates listening?
- **Processing.** Is input handled locally or sent to an external service? What information is transmitted?
- **Storage.** Are prompts, audio, generated explanations or technical logs stored? If so, for how long and by whom?
- **Access.** Can teammates, employers, vendors or researchers see a user's requests?
- **Control.** How can someone stop the interaction, clear a session or decline participation?

For research and testing, participation should be voluntary. Participants should know the study's purpose and what will be recorded, and quotations should be anonymised before publishing. Images, recordings, employer names and raw transcripts should only be uploaded when consent and permissions cover public GitHub publication.

## 4. Decisions and trade-offs across the design process

**Narrowing the product is itself an ethical choice.** The earlier concept explored recording meeting conversations, saving unfamiliar terms, producing recaps and using a phone companion. Those ideas could bring convenience, but they also increase the amount of sensitive workplace information captured and make the product's role harder to explain. The current narrower scope focuses on plain-language jargon explanation through the BMO interface, without meeting notes or a second app. This reduces the intended data needs, but does not establish that the implemented software is private by default.

**Public versus private assistance remains unresolved.** A friendly physical robot can make support visible and normal for a team. The same visibility can make someone self-conscious. Earlier feedback differed by situation: some participants valued a shared object, while others preferred to look things up discreetly. The appropriate response is not to declare one mode universally better, but to let user testing determine whether the interface is sufficiently discreet while preserving the co-located experience.

**Explanation versus authority is another tension.** BMO can help a newcomer interpret jargon, but it cannot reliably know every company's conventions, promises or policies. A short explanation should be framed as assistance for understanding, not an instruction that overrides a supervisor, a written policy or an agreed task description.

## 5. Responsibilities, limitations and next ethical review

We take responsibility for honestly explaining the prototype's capabilities, limiting unnecessary collection, making participation non-coercive, using participant-safe evidence, and checking whether the interaction helps people communicate. A workplace owner would have additional obligations around lawful processing, employee access, retention and monitoring, which are beyond what this proof of concept establishes.

## Sources

Ethics for Designers. (n.d.). *Ethical Disclaimer.* https://www.ethicsfordesigners.com/ethical-disclaimer (the five-step ethical review method used above).

Loke, L., & Matthews, B. (2020). Scaffolding of interaction design education towards ethical design thinking. In *Design Thinking in Higher Education* (pp. 165–181). Springer. https://doi.org/10.1007/978-981-15-5780-4_8 (context for values-sensitive ethical reflection; not claimed as the method directly applied here).

Co-Lingo Team 5. (2026). *Round 1 interview synthesis; Round 2 interview synthesis; formative prototype feedback.* DECO3500 project repository. (All located in the [wiki](https://github.com/natashalim-uq/DECO3500_Co-Lingo/wiki).)