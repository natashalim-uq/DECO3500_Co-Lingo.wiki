**Project:** Co-Lingo / BMO · **Domain:** Workplace onboarding and corporate jargon · **Team:** 05

---
## Full Design Journey from Weeks (2-12)
---

**Project:** Co-Lingo — BMO, a contextual workplace-language companion  
**Related Wiki pages:** [[Ethical-Considerations]]  
**Project repository:** [DECO3500_Co-Lingo](https://github.com/natashalim-uq/DECO3500_Co-Lingo)


## Project timeline at a glance

| Week | Main activity or turning point | Key output |
| --- | --- | --- |
| 2 | Team formation and domain selection: smart dressing with AI for music events | Domain research, first ACM papers, Time-Space Matrix mapping |
| 3 | Tutor feedback that the concept was not social, followed by the decision to pivot | Alternative concepts, and the move to language learning for work proficiency |
| 4 | Brainstorming in the new domain and narrowing to corporate jargon | Criteria mapping, first interview questions, tutor feedback on the robot's role |
| 5 | **Design proposal presentation** | Proposal, plan of work and methods, peer feedback |
| 6 | Writing the interview guides and running Round 1 | Two guides, six participants, transcripts |
| 7 | Refine the workplace-language problem and explore social implications | Research-led evaluation questions |
| 8 | Build corporate-vocabulary **Figma app** and early **cardboard BMO + ChatGPT** demonstration | Two different approaches to test the same problem |
| 9 | Interpret interview and prototype feedback; reflect on the design stand-up | Evidence for shifting from learning sessions to in-the-moment support |
| 10 | Narrow the experience around the **physical BMO** and its explanation interface | Focused concept and prototype refinement |
| 11 | Develop the physical/screen presentation and tradeshow communication | Updated artefact, poster and short pitch |
| 12 | **Tradeshow and tutor/visitor feedback** | Live demonstration, feedback and future-design priorities |

---

## Week 2 — Choosing a domain and finding out what the brief actually asked for

**Design question:** What domain do all five of us want to spend a semester on, and what does the course mean by social and mobile?

### Activities and evidence

We formed the team and ranked the domain list together, weighing which options the whole group was interested in rather than going with a single person's preference. Our first choice was **Smart Dressing with Artificial Intelligence for Music Events**, picked because fashion was something all of us had some interest in.

Each of us then worked through the individual Blackboard activity, which set the pattern for how we researched for the rest of the semester. We read the proposal brief to work out what had to exist by Week 5, found two ACM Digital Library papers each, pulled design implications from them, placed our domain on the Time-Space Matrix, identified the human values involved and sketched the methods we would use to investigate the domain. We searched the library directly rather than following links out of AI summaries, which the activity specifically warned against.

One of the papers we brought back was [Generative AI in Fashion: Overview](https://dl.acm.org/doi/10.1145/3718098). Our early concepts came out of that reading: a music festival angle, AI-assisted smart dressing, and a social app where people post an outfit and tag the shops each item came from so others can follow and react.

![Our first domain, smart dressing with AI for music events](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Week2_Domain.png)

*Figure 1. Our Week 2 domain selection.*

### What we learned

The Time-Space Matrix was the first thing that made us uneasy. Our concepts sat comfortably in the mobile column, since dressing for an event is tied to a place and a moment, but we struggled to put anything meaningful in the social column. At this point we assumed that was something we could fix later with features.

### Decision and reflection

We committed to the fashion domain and planned to develop the shortlist-and-vote concept further. Our next step was to bring it to the tutor for a check on whether it met the course definitions.

**Evidence:** Week 2 research document · [Generative AI in Fashion: Overview](https://dl.acm.org/doi/10.1145/3718098)

---

## Week 3 — The idea was not social, and we could not fix it

**Design question:** Can our smart dressing concept be made genuinely collaborative, or is the problem deeper than the feature set?

### Activities and feedback

We took the concept to the tutor: for a given event, AI shortlists clothes that suit it, each user picks a section of the outfit to style, the parts combine into one look, and people vote on their favourites. The tutor's response was that this was **mobile but not social**. Voting on a finished outfit is not collaboration. Awareness, coordination, articulation work and mutual learning were all absent, because nobody had to negotiate anything with anyone.

The tutor offered a fix: divide an outfit into parts, with one person choosing the head item, another the top, another the shoes and so on, so a single outfit is built collectively. That would have been genuinely collaborative. The problem was that we wanted the experience to work at scale for concerts, and coordinating that across a large audience and a performer did not hold together.

We spent the rest of the week generating alternatives, including a session with Claude Sonnet 5 where we gave it the course's own definitions of social and mobile and asked for concepts that met them.

> **AI use disclosure.** Claude Sonnet 5, 18 August 2026, used for idea generation during concept development. We supplied the course definitions and our tutor's critique, and evaluated the returned concepts ourselves against the same criteria.

That produced five directions: group coordination for a shared event, AI-brokered wardrobe borrowing between nearby people, mentor and mentee co-styling, synchronous shared getting-ready sessions, and a group planning app covering availability, dress code and bill splitting.

### What we learned

Some of those concepts did satisfy the social criteria on paper. What none of them fixed was the thing underneath, which was that we had no evidence anyone needed the product. We could keep generating ideas that ticked boxes, but we were designing from a domain we liked rather than from a problem we had found. Searching for more fashion research was not producing anything about how people interact with each other either, only about AI pipelines and consumer behaviour.

### Decision and reflection

Over the weekend before Week 4 we met as a group and agreed to pivot. We went back to the domain list and took our second preference, **#13 Language Learning for Work Proficiency**, planning to brainstorm it in class and get a tutor check early rather than developing it alone for weeks as we had with fashion.

**Evidence:** Tutor feedback, Week 3 studio · Team meeting notes, pre-Week 4 · [Fashion research plan](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/early-concepts)

---

## Week 4 — A new domain, and the question of who the technology is actually for

**Design question:** Within language learning for work, what specific problem is worth designing for, and who should the technology support?

### Activities and evidence

We brainstormed in class, again using AI alongside our own ideas, and came out with five concepts: real-time phrase coaching triggered by calendar and location, a buddy system pairing a learner with a fluent colleague for short practice moments, shared workplace situation simulations for cohorts of new hires, a team glossary built from the jargon a team actually uses, and location-triggered practice prompts between coworkers who sit near each other.

Two pieces of research pulled us toward a narrower problem. [Bachman and Clark (1987)](https://journals.sagepub.com/doi/abs/10.1177/0002716287490001003) argue that language proficiency is multidimensional and that a test score does not capture someone's ability to communicate in a real situation. That gave us the pain point we kept returning to: my test score does not represent how well I can communicate. Separately, a [thesis on onboarding practices for cross-cultural employees](https://www.theseus.fi/bitstream/handle/10024/899433/Onboarding_Practices_for_Cross.pdf?sequence=1) found that standard onboarding is not effective for workers from different cultural backgrounds, and recommended mentorship and buddy systems as the fix.

We also read the [HRI 2025 robot language learning replication study](https://dl.acm.org/doi/10.5555/3721488.3721612), where learners taught by a humanoid robot showed significant gains in emotional engagement, cognitive engagement and intrinsic motivation while the teacher-led control group showed none. The mechanism the authors credit is non-judgmental feedback that removes the fear of answering incorrectly. That principle, rather than the dyslexia context of the study, is what carried over to our thinking.

What settled the direction was our own experience. Several of us had encountered how much jargon a workplace runs on, particularly in consulting, and how little of it anyone explains. If we found it hard, someone working in a second language would find it harder. Our secondary research backed that up: there is very little support designed for ESL workers trying to integrate into a workplace.

We tested the concept against the course criteria before committing:

| Criterion | How the concept uses it |
| --- | --- |
| Articulation work | Both people have to explain and negotiate what a phrase means here |
| Conversation | Support sits inside a real exchange rather than replacing it |
| Interaction | Two-way between newcomer and coworker |
| Mutual learning | The coworker learns how to explain, the newcomer learns the phrase |
| Context-specific | Tied to the meeting or handover happening now |
| Context-aware | Meaning depends on the situation the phrase was said in |
| Location-aware | The workplace is where the language is used |

Target users at this point were graduates and international students. We then drafted our first interview questions on Miro.

![Our interview questions drafted on Miro](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Week4_InterviewQuestions.png)

*Figure 2. Week 4 interview question drafting.*

### Tutor feedback

The feedback changed how we thought about the robot's role rather than the domain. The tutor pushed us to be clear about what the technology adds and what it takes away: what does it do specifically, who is it supporting, and what is it teaching. The alternative framing offered was that the **coworker**, not the learner, could be the target. The robot would support the person doing the teaching by suggesting phrases and ways of explaining, rather than supporting the learner directly. There was also a reminder that the device would be owned by the workplace, which carries its own implications.

The second studio added direction on the research itself: keep searching the ACM library, look at socioconstructivism, keep the problem broad for now, document the fashion to language iteration rather than hiding it, include the potential solution as a concept, and propose more than one solution.

### What we learned

Framing a tool as supporting the learner puts the learner in a deficit position. Framing it as supporting the coworker changes who is being helped and what the interaction looks like. We did not resolve this in Week 4, and the tension between the two framings stayed with the project.

### Decision and reflection

We committed to a corporate jargon assistant for workplace onboarding and began preparing the Week 5 proposal. Our next step was to put both the robot-only and robot-plus-app framings in front of real people rather than arguing about them internally.

**Evidence:** [Bachman and Clark (1987)](https://journals.sagepub.com/doi/abs/10.1177/0002716287490001003) · [HRI 2025 robot language learning study](https://dl.acm.org/doi/10.5555/3721488.3721612) · [Cross-cultural onboarding thesis](https://www.theseus.fi/bitstream/handle/10024/899433/Onboarding_Practices_for_Cross.pdf?sequence=1) · Week 4 Miro board

---

## Week 5 — The design proposal

**Design question:** Can we state the problem, the evidence and a plan of work clearly enough for people outside the team to challenge it properly?

### What we presented

We delivered our design proposal covering the domain statement, the problem space and its supporting research, the three concepts we had explored, our design opportunities, target audiences and a plan of work.

The plan of work was built around what we knew against what we did not. We knew from the HRI study that non-judgmental, robot-based practice drives more engagement than teacher-led instruction, particularly for people afraid of making mistakes. We knew rehearsed fluency tends to collapse under real social pressure, and that buddy pairing reduces onboarding friction. What we did not know was whether any of this held in a workplace, whether robot-plus-app beat robot alone, whether our nudges would read as helpful or intrusive, and where support turns into a crutch.

The method sequence we proposed was interviews with two linked groups, then a concept validation session comparing the robot-only and robot-plus-app framings, then a Wizard of Oz test of the core mechanic by manually sending a phrase suggestion five minutes before a meeting, then a proof of concept building the core interaction and simulating the rest.

| | | |
| --- | --- | --- |
| ![Proposal slide 1](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Co-Lingo_DesignProposal%20Week%205%201%20of%205.png) | ![Proposal slide 2](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Co-Lingo_DesignProposal%20Week%205%202%20of%205.png) | ![Proposal slide 3](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Co-Lingo_DesignProposal%20Week%205%203%20of%205.png) |
| ![Proposal slide 4](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Co-Lingo_DesignProposal%20Week%205%204%20of%205.png) | ![Proposal slide 5](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/process/Co-Lingo_DesignProposal%20Week%205%205%20of%205.png) | |

*Figure 3. Our Week 5 design proposal.*

### Peer feedback

The most frequent comment, raised by at least four separate groups, was a question we could not answer cleanly: are you helping people learn a language, or helping people communicate at work? Several groups also asked us to narrow the audience, and one asked whether we had access to that audience at all, given how specific new ESL employees are. Two groups asked how smart dressing related to the current problem space, which told us the pivot was visible and needed explaining rather than glossing over.

Three pieces of feedback went further than scope. One group asked how we would support workers who need help but do not want coworkers to know they are struggling. Another pointed out that our mutual learning claim looked one-sided, since the lower-proficiency person mainly receives help, and suggested designing so both people benefit. A third challenged the premise directly: jargon is learned firsthand, it is not always necessary, and native speakers who are new to an industry do not know it either. Others suggested alternative investigation methods such as workplace observation and self-rating before, during and after work, and warned that AI can be wrong or misleading with language.

The full set of comments is archived on the [peer feedback page](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/feedback%20from%20week%209%20standup).

### What we learned

Taken together, the feedback did three things to the project. The learn-a-language versus communicate-at-work question became the thing we had to resolve before anything else, and resolving it toward communication is what eventually narrowed us to jargon. The challenge that native speakers also struggle with jargon initially felt like an objection, but it turned out to strengthen the concept: it meant we could frame the tool around newcomers generally rather than ESL workers specifically, which removes the stigma problem a later interview participant raised independently. The question about people who do not want colleagues to know they are struggling went straight into our interview guide, and privacy and discretion stayed a requirement from that point to the final build.

### Decision and reflection

We kept the domain and narrowed the framing toward workplace communication. The next step was to stop reasoning about what users might want and ask them.

**Evidence:** [Week 5 design proposal](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/process) · [Peer feedback archive](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/feedback%20from%20week%209%20standup)

---

## Week 6 — Writing the interview guides and running Round 1

**Design question:** What do people in this situation actually experience, and what would they want from a device like this?

### Designing the instrument

Before interviewing anyone we wrote two separate guides, because the Week 4 tutor feedback about who the technology supports meant we needed both sides of the interaction.

The first guide was for **coworkers supporting a colleague with limited language proficiency**, covering how they currently explain things, how much extra time it takes, whether the communication load falls unevenly on one or two people, and what successful inclusion would look like in a team meeting. The second was for **employees using English as an additional language**, covering who they turn to, whether they have avoided asking for help and why, what asking feels like one-on-one versus in a group, and whether they have felt they were slowing the group down.

Both guides ended with questions that went past usability. We asked whether a company-owned device would change how someone felt about using it, whether they would worry about a record of their language struggles reaching management, and whether the tool might make coworkers rely on it instead of trying to understand the person. The last question in each guide asked what a tool probably cannot fix no matter how well designed, which was deliberate: we wanted at least one question that could not be answered by agreeing with us.

We built the questions against the course material on writing good interview questions, keeping them open and grounded in specific past events rather than hypotheticals where possible.

### Running the interviews

We interviewed six participants in this round. Three were people using English as an additional language describing their own experience at work, and three were coworkers or students who support colleagues through a language barrier. The non-native speakers carry most of the design evidence, since the supporters can only report what they observe from outside.

### What we learned

The thing we had not expected was how consistently participants rejected being singled out. Two independently said they would not want a tool identified with international employees, and one imagined colleagues saying it is the robot for people who cannot speak English. That lined up with the peer feedback from Week 5 about native speakers also not knowing jargon, and pointed the same way.

### Decision and reflection

We had transcripts but not yet an analysis. Interpreting them, and working out what they meant for the shape of the tool, is where Week 7 starts.

**Evidence:** [Round 1 interview synthesis](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) · Interview guides, Week 6

---

## Week 7 — From language learning to participation in a real conversation

**Design question:** Are we simply teaching business terms, or supporting people when unfamiliar expressions interrupt workplace communication?

### Activities and evidence

Our team's direction centred on people entering workplaces where ordinary English fluency does not guarantee familiarity with company language. Corporate expressions such as **KPI**, **circle back**, and **EOD** can carry implied responsibilities that are hard to infer from the words alone. Early [interview summaries](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) describe two linked issues: missing the intended meaning and feeling uncomfortable interrupting coworkers to ask for clarification. This led us to think about the *social setting* of communication, not only vocabulary knowledge.

In the Week 7 studio, concepts from social and mobile computing and readings on groupware sharpened the questions we wanted to test. Grudin's discussion of groupware (1994) prompted us to consider who bears the cost of an interaction: if a newcomer must leave the discussion or perform several steps, the learning tool might unintentionally increase their participation burden. Hollan and Stornetta (1992) also encouraged us to ask what a new computing form adds to an existing human practice.

### What we learned

A support tool can be linguistically helpful but socially disruptive. The meaningful outcome is not simply remembering a business term: it is **understanding what a colleague means and rejoining the conversation**.

### Decision and reflection

We continued exploring a language-learning interface while keeping a second design possibility open: a companion that could offer clarification *during the workplace activity itself*. At this stage, neither option was assumed to be the final design. We needed prototypes to expose what users gained and what they lost by shifting attention away from the conversation.

**Evidence:** [Round 1 interviews](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) · [Early language concepts](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/early-concepts).

---

## Week 8 — Two prototypes, one central design problem

**Design question:** Should Co-Lingo be a dedicated vocabulary-learning app or a situated helper that works alongside communication?

### A. We built a corporate-vocabulary Figma app

We started on paper. The low-fidelity sketches mapped out a landing page, a home screen built around a word of the day, a practice flow, a saved-words collection, progress tracking and a profile. Sketching first let us settle the structure before committing to any visual design.

| | |
| --- | --- |
| ![Low-fidelity app sketches, page 1](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/low-fidelity/Low-Fid%20Prototype%201%20of%202.png) | ![Low-fidelity app sketches, page 2](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/low-fidelity/Low-Fid%20Prototype%202%20of%202.png) |

*Figure 4. Our low-fidelity app sketches. Left: the landing and home screens. Right: the remaining pages, covering practice, words, progress and profile.*

From those sketches we built a [working interactive Figma Make app prototype](https://www.figma.com/make/4cYE3d1leQFpmXht1OIT3T/Create-app-interface?p=f&t=9rGGHJmfjgRlRXkB-0) inspired by Duolingo's learning approach, but tailored to **workplace and business terminology**. Its topics and word examples included **KPIs, deadline, presentation, feedback, agenda, collaborate, and stakeholder**. This was a genuine Week 8 design artefact rather than a hypothetical app idea.

| | | |
| --- | --- | --- |
| ![Figma start screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Start.png) | ![Figma home screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Home.png) | ![Figma words screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Words.png) |
| ![Figma practice screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Practice.png) | ![Figma progress screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Progress.png) | ![Figma profile screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/design/figma/Prototype_Figma_Profile.png) |

*Figure 5. The full set of high-fidelity screens: start, home, words, practice, progress and profile. The [interactive version](https://www.figma.com/make/4cYE3d1leQFpmXht1OIT3T/Create-app-interface?p=f&t=9rGGHJmfjgRlRXkB-0) is still live, and the exports are in the [Figma folder](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/figma).*

The app had educational potential for preparation or independent practice. However, we identified a key mismatch between **practice away from work** and **support at the moment misunderstanding occurs**. To use the app during a meeting, a worker might have to look away, navigate a screen, search a term and interpret the explanation while colleagues continued speaking. The very tool designed to help participation could demand enough attention to make a person miss more of the discussion.

This concern is consistent with our primary evidence: [Round 1 interviews](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) describe workplace exchanges happening too quickly for users to stop, search and return; [Round 2 interviews](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround2.md) similarly value one-step, immediate assistance. These findings **support the rationale for a pivot**; they do not constitute a controlled comparative test proving that the Figma app failed.

Instead of putting our solution into an app that requires the full attention of a user from conversations, hence not making them fully present. We tried to think of different ways in how a language assistant could be mobile while also still not require the full attention of the user, which was based on some of our interview feedback. The solution needed to also be social and aided communication and understanding in real-time. Hence we came up with a physical robot as our idea.

### B. Earliest sketch of the robot

Alongside the app, the companion idea moved from a description to a drawing. This is our earliest sketch of BMO. We wanted it to have a screen where users could either type or speak into, with the help of AI agents which can enable that. We also added wheels so that it is portable and can move around the office. An antenna so it could be connected to the office WiFi and translate words.

![Earliest low-fidelity sketch of BMO](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype_LowFidelity.jpg)

*Figure 6. The earliest sketch of BMO, drawn while the app was still the leading option.*

After refining our idea, we made a much clearer sketch of BMO with more details. Later that week we went shopping for the physical materials to build the prototype.

### C. Prototype 1: cardboard BMO with a ChatGPT-powered interaction

At the **Week 8 second team stand-up and design exhibit**, we demonstrated an early **physical cardboard robot** with a screen. We used **ChatGPT as the prototype's explanation interface**: a participant could speak, ask what a corporate expression meant and receive an explanation. Since this prototype was still very early, we stuck with using ChatGPT interface instead of making a new one since most people are familiar with it so testing with it should be faster and simpler rather than coding a new one from scratch. It also fit our main goal which was to allow ESL workers to understand the context of corporate jargon in the conversation, enabling mutual understanding between co-workers.

| | |
| --- | --- |
| ![Prototype 1 sketch](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototype1_Sketch.png) | | ![Prototype 2](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/prototype/Prototoype1_Full.jpeg) |

*Figure 7. Left: the Prototype 1 sketch, showing the trolley base, the screen position and the yarn handle. Right: the build itself, an unpainted cardboard body with an inserted display.*

![Prototype 1 positioned on a chair during testing](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype1_InChair.jpeg)

*Figure 8. Prototype 1 in position for a test session. Its size is part of the finding: a device this visible is hard to use without everyone in the room noticing.*

The Week 8 prototyping lecture made this approach defensible. **Houde and Hill (1997)** distinguish between a prototype's *role*, *look and feel*, and *implementation*. Our cardboard form and ChatGPT interaction could test BMO's **role in the exchange** and users' impressions of its physical presence, while the technical implementation remained provisional. The evaluation lecture also asked us to study **multiple people interacting in context**, not only whether a single participant could operate a screen.

### D. Testing at the design exhibit

We ran two test sessions at the exhibit. Each used three people: the participant, one coworker, and a supervisor role played by a researcher. The supervisor delivered a fast verbal briefing containing a process change, an urgent instruction with a deadline and one easily mishearable detail, using real jargon such as QBR, EOD, triage your backlog and circle back. Nobody was told when or whether to use the robot, because we wanted to see the unprompted first instinct.

| | |
| --- | --- |
| ![Test session 1](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/evaluation/Test_1.png) | ![Test session 2](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/evaluation/Test_2.png) |

*Figure 9. The team demonstrating the test procedure at the Week 8 design exhibit, with the robot on the table and available to anyone in the conversation.*

### Decision and reflection

We did **not** erase the app from the project history. It was a valuable prototype that revealed a conflict between gamified, individual learning and real-time collaborative work. The design direction became **BMO as a present, desk-based helper** capable of supporting a workplace conversation with shorter, more contextual explanations. At this point, ChatGPT was an **early interface stand-in**, not evidence that BMO already understood entire meetings or reliably tracked speaker context.

**Evidence:** [Interactive Figma app](https://www.figma.com/make/4cYE3d1leQFpmXht1OIT3T/Create-app-interface?p=f&t=9rGGHJmfjgRlRXkB-0) · [Figma screen exports](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/figma) · [Low-fidelity app sketches](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/low-fidelity) · [BMO prototype archive](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/prototype) · [Week 8 prototype evaluations](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md)

---

## Week 9 — Evaluation: a robot must do more than translate on request

**Design question:** If BMO is effectively a chatbot placed inside a cardboard robot, what makes it valuable in a conversation?

### Activities and feedback

We presented our progress at the Week 9 formative stand-up, where every member spoke to their own contribution. The deck covered our user research findings and analysis methods, how we had incorporated peer feedback, our current experience requirements with supporting interview excerpts, the early prototypes including the robot, and what we had learned from testing. The full deck is in the repository: [Stand-up Week 9](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evidence/Stand-up%20Week%209%20DECO3500.pdf).

We also reflected on the Week 8 exhibit and early prototype evaluation. The repository's [prototype evaluation synthesis](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md) attributes feedback to **Tom** that the early setup was "just using ... chat," and that the presentation of information should eventually move beyond a basic text-chat interface. The same synthesis records another tester's concern that the conversation went too quickly to know **which phrase to ask about**. This is a stronger critique than simply disliking the robot's appearance: the prototype did not yet establish enough *contextual advantage* over opening a generic translation or chat service.

Our team therefore explored a **future proactive and context-aware BMO**: a robot that could, with appropriate controls and consent, recognise jargon during a conversation, take account of its context and explain the intended meaning when requested. Participants also suggested value in a future **conversation recap** if unfamiliar expressions were missed in the moment. **These were design possibilities, not implemented Week 8 or Week 12 capabilities.** BMO was **not** a working meeting-note-taking tool.

### The trade-off we could not ignore

The same interview research also highlights discomfort about being visibly singled out and concerns about recording. Proactive listening could reduce interruptions, yet automatically capturing coworkers' speech would raise substantial **privacy, consent and trust** questions. A future implementation would need a clear listening state, user control, appropriate consent and careful limits on any retained data.

### Decision and reflection

Our key shift was from asking *"Can BMO define this phrase?"* to asking *"Can BMO help people maintain shared understanding without breaking the flow of communication?"* This framed the next iteration around contextual usefulness, speed and respectful interaction. We retained the awkward evidence, that some participants might rather ask a person or use a computer, because it challenged the necessity of the robot rather than simply confirming our idea.

**Evidence:** [Stand-up Week 9 deck](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evidence/Stand-up%20Week%209%20DECO3500.pdf) · [Prototype-test synthesis, including feedback attributed to Tom](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md) · [Round 1 privacy and discretion findings](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) · [Round 2 contextual accuracy findings](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround2.md)

---

## Week 10 — Refining BMO's physical presence and interaction scope

**Design question:** How can BMO feel approachable without taking over the workplace interaction?

### Design development

We shifted our priority away from making the standalone Figma learning app the final deliverable and concentrated on the **physical BMO prototype and its on-device interaction**. This did not mean the app's vocabulary ideas were wasted; they clarified the kind of language content BMO should explain. What changed was the **timing and form of assistance**: support integrated into a shared situation rather than a separate learning session requiring sustained attention.

![Prototype 2 sketch](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype2_Sketch.png)

*Figure 10. The Prototype 2 sketch, working through screen placement, body proportions and how the robot would be moved.*

The team worked through physical prototyping and interface questions, including screen visibility, how a person addresses BMO, and how the device might communicate a short answer. The second build kept the wheeled base and added a string handle so it could be pulled by hand, but weight and stability were a problem from the start.

| | | |
| --- | --- | --- |
| ![Prototype 2 from the front with no screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype2_FrontNoScreen.png) | ![Prototype 2 from the left side](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype2_SideLeft.png) | ![Prototype 2 with the pull string attached](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype2_WithString.jpeg) |

*Figure 11. Prototype 2 from three angles. Left: the body with the screen removed, showing the internal structure. Centre: the side profile and wheeled base. Right: the string handle used to move it by hand, which was mobile in principle but awkward in practice.*

### Designing for psychological safety

The [interview syntheses](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) report that some newcomers hesitate to ask repeated questions because they fear appearing less capable. **That concern comes from our interviews, not proof from the Week 7 readings that a friendly robot will resolve anxiety.** We therefore explored a rounded, colourful design and a simple friendly face to make BMO look more inviting than an overtly formal workplace device. This is a **design hypothesis**, not a measured reduction in anxiety. We would need user evaluation to determine whether it feels reassuring, distracting or overly conspicuous in different workplaces.

### Decision and reflection

The priority became *low-effort interaction and a calm, readable explanation*. We also recognised a tension: making BMO cute and noticeable could normalise its use, but drawing attention to a person using it could undermine discretion. Future testing should therefore study BMO in realistic social settings and offer quieter methods of access where appropriate.

**Evidence:** [BMO physical prototype photographs](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/prototype) · [Interview discussion of workplace embarrassment](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md)

---

## Week 11 — Preparing a clear and evidence-based tradeshow experience

**Design question:** Can a visitor understand the workplace problem, our design reasoning and the physical interaction within a short demonstration?

### The final build

Prototype 3 resolved what Prototype 2 had exposed. We removed the wheels, halved the size and moved to a desk-sized body that a person carries rather than pulls. The sketch below records the decisions: an animated face on the screen, a line of text showing the term most recently asked about, arms and legs made from puffs, and a yarn handle on top.

![Prototype 3 sketch](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_Sketch.png)

*Figure 12. The Prototype 3 sketch. The wheels are gone and the body is smaller, both in response to participants saying they would use it more if it were less conspicuous.*

| | |
| --- | --- |
| ![Prototype 3 with no screen](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype3_WithNoScreen.jpeg) | ![Prototype 3 with the screen face, front view](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_WithScreenFaceFront.png) |

*Figure 13. Left: the painted body before the screen went in. Right: the finished robot with its face displayed.*

### Activities and presentation decisions

In preparation for the Week 12 tradeshow, we developed **BMO poster materials**, a short explanation of the concept and a demonstration focused on the robot. The Week 11 class teaching specifically cautioned against both **text-heavy academic posters** and **beautiful but purely promotional posters**. We aimed instead to present the need for help with corporate jargon, the physical solution and the evidence behind it, while keeping the actual interaction visually prominent.

![Team 05 BMO poster](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/tradeshow/DECO3500%20Team%2005%20BMO%20Poster%201.png)

*Figure 14. One of our BMO poster designs. The page [[Posters]] contains both versions.*

Our presentation concept focused on a simple workplace scenario: one coworker uses unfamiliar jargon, the newcomer seeks a plain-language explanation, and the people then confirm the intended action. This emphasises the **social outcome** rather than suggesting that a standalone vocabulary score or a cute robot face is sufficient to demonstrate success.

### Decision and reflection

We prepared to describe clearly which elements were **working in the demonstration** (such as the physical robot and speech-based explanation), which were **simulated or supported by existing services**, and which were **future goals** (such as robust contextual listening or recaps). Transparency was important because an impressive physical exhibition could otherwise imply much more technical autonomy than was established.

**Evidence:** [Tradeshow posters](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/tradeshow) · [BMO prototype images](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/prototype)

---

## Week 12 — Tradeshow: what visitors experienced and what needs to change

**Design question:** How does a speaking, screen-based robot affect communication in a shared workplace environment?

### What we exhibited

The **Week 12 tradeshow** brought together our physical BMO robot, its friendly screen face, voice-based explanation demonstration and our presentation posters. Visitors could encounter the concept as a tangible workplace companion rather than only an app mock-up.

| | |
| --- | --- |
| ![BMO at the tradeshow with its screen face](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_Cropped.png) | ![BMO from the side at the tradeshow](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_WithScreenFaceSide.png) |

*Figure 15. BMO at the Week 12 tradeshow. The friendly screen face and desk-sized body support the intended approachable identity, though the images do not demonstrate speech-recognition accuracy.*

### Feedback from tutors and visitors

The following are **qualitative points reported by our team after conversations at the tradeshow**. They are not presented as quantified findings or verbatim participant quotations.

| Feedback / discussion | Why it matters | Future design opportunity, **not implemented** |
| --- | --- | --- |
| **Speaking aloud may interrupt a meeting** | A public spoken explanation could disrupt turn-taking or expose who needed help. | **Private audio mode:** individual user whispers a request into an earpiece or headset and hears the response privately; compare this against shared use. |
| **Spoken answers need another accessible channel** | Noise, auditory access needs and fast responses can make speech alone inadequate. | **Subtitles or text captions** on BMO's screen accompanying spoken explanations. |
| **English-only interaction limits inclusion** | A newcomer may understand complex ideas best in another language. | **Multilingual input and response**, with careful testing of jargon and cultural nuance. |
| **BMO could support group onboarding too** | New workers learn local vocabulary socially, not only as individuals. | Investigate a **facilitator mode** for introductions, group icebreakers and ESL-friendly onboarding activities. |

We also discussed a longer-term ambition for **context-aware assistance** that could recognise jargon during meetings, preserve relevant context and offer a useful recap on request. This remains a **future design proposal**. It introduces consent and information-retention questions, so it cannot be assumed safe or treated as an existing BMO feature.

### What we learned

Our earlier pivot was reinforced by a further trade-off. Moving away from the phone app reduced the need to look down at an entirely separate learning experience, but **a robot that replies aloud can still interrupt the social situation it was designed to support**. The relevant question is not only how quickly BMO answers, but *who hears the answer, when it arrives, and whether the original conversation can continue naturally*.

The suggestion to add captions likewise broadened the scope of accessibility beyond language ability. Even with simple explanations, people may need to **read**, **hear**, **repeat** or **verify** information in different ways. A single interaction channel is unlikely to be appropriate for every workplace.

### Final reflection and next-step evaluation

Due to time constraints and noise of the tradeshow, we did not do measured testing and recording of BMO's proposed effects. In the future if we ever do another evaluation we would stage a short, realistic briefing with a newcomer and coworker, compare public audio against more private assistance, and observe interruptions, time away from conversation, successful clarification and return to the human task. We would also test caption usefulness, multilingual explanations and whether BMO's cute appearance actually reduces discomfort.

**Evidence:** [Tradeshow posters and materials](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/tradeshow) · [BMO prototype photos](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/prototype) · Team-reported Week 12 discussions with tutors and visitors

---

## Consolidated design decisions: research → feedback → change

| Decision ID | Earlier concept | Evidence / tension | Decision or proposal | Evidence status |
| --- | --- | --- | --- | --- |
| **D01: Workplace meaning** | Teach general business vocabulary | Round 1/2 interviews show that intention depends on context. | Explain meaning and likely action in a workplace situation. | Research-informed direction |
| **D02: App → in-the-moment companion** | Week 8 Duolingo-like Figma app | During meetings, changing attention to a separate app risks missing further conversation; interview summaries emphasise speed. | Prioritise physical BMO and shorter, situated interaction. | **Pivot made**; no controlled app-vs-robot study |
| **D03: ChatGPT → distinct BMO interaction** | Week 8 cardboard robot using ChatGPT as UI | Prototype feedback associated with Tom questioned reliance on a standard chat interface. | Pursue more immediate, contextual BMO support. | Early prototype tested; context-aware system **proposed** |
| **D04: Friendly appearance** | Plain cardboard robot | Interviewees describe embarrassment around clarification. | Refine BMO's approachable face and form. | Appearance evidenced; psychological effect untested |
| **D05: Low-interruption output** | Robot speaks responses aloud | Week 12 visitor/tutor feedback reports possible interruption and requests captions. | Investigate earpiece and screen subtitles. | **Future work** |
| **D06: Broader inclusion** | English jargon explanations | Team's Week 12 discussions identify varied language and group-onboarding needs. | Investigate multilingual support and icebreaker facilitation. | **Future work** |

## What our documentation can and cannot establish

The repository contains artefacts for the Week 8 Figma designs, physical prototype evolution, interview syntheses, early evaluation and tradeshow posters. The Figma link and the three team-provided photographs supplement that trail. These sources do not establish detailed attendance and ownership at each weekly meeting, reliable speech-recognition performance, working automatic listening/recap functions, a statistically meaningful sample, or measurable tradeshow impact. Original research notes should be checked for consent and anonymisation before any identifiable material is publicly distributed.

---

## How the design changed: the sketches

| | | |
| --- | --- | --- |
| ![Prototype 1 sketch](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype1_Sketch.jpg) | ![Prototype 2 sketch](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype2_Sketch.png) | ![Prototype 3 sketch](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototype3_Sketch.png) |
| **Prototype 1**, Week 8 | **Prototype 2**, Week 10 | **Prototype 3**, Weeks 11 and 12 |

*Figure 16. Three sketches, three stages of the same idea.*

Prototype 1 was a tall trolley on wheels, designed so the robot could be brought to whoever needed it. Prototype 2 kept that logic but made the screen and body proportions explicit, and in doing so showed how much of the design was being spent on moving something heavy. Prototype 3 abandoned mobility by wheel entirely and shrank the body to desk size, which was the single change our testing most clearly asked for.

## How the design changed: the physical builds

| | | |
| --- | --- | --- |
| ![Prototype 1 build](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype1_Full.jpeg) | ![Prototype 2 build](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype2_Right.png) | ![Prototype 3 build](https://raw.githubusercontent.com/natashalim-uq/DECO3500_Co-Lingo/main/prototype/Prototoype3_WithScreen.jpeg) |
| **Prototype 1**, Week 8 | **Prototype 2**, Week 10 | **Prototype 3**, Weeks 11 and 12 |

*Figure 17. The same progression in cardboard.*

Prototype 1 was bare cardboard with a tablet pushed into a slot, built fast enough to test at the Week 8 exhibit. Prototype 2 refined the structure and added the wheeled base and string, which is where the weight and stability problems became obvious. Prototype 3 is painted, roughly half the size, and has no wheels at all. The shrinking across these three images is the clearest record of our research changing the build.

---

## Research, theory and project sources

### Project artefacts

| Source | What it holds | Link |
| --- | --- | --- |
| Physical prototypes | All sketches and photographs of Prototypes 1 to 3 | [/prototype](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/prototype) |
| Design process artefacts | Week 2 domain selection, Week 4 interview questions, Week 5 design proposal | [/design/process](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/process) |
| Low-fidelity app sketches | Paper sketches of the app before the Figma build | [/design/low-fidelity](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/low-fidelity) |
| Figma app | Interactive prototype and exported screens | [Figma Make prototype](https://www.figma.com/make/4cYE3d1leQFpmXht1OIT3T/Create-app-interface?p=f&t=9rGGHJmfjgRlRXkB-0) · [/design/figma](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design/figma) |
| Week 9 stand-up deck | The formative progress presentation | [Stand-up Week 9](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evidence/Stand-up%20Week%209%20DECO3500.pdf) |
| Peer feedback | Comments received on our presentations | [Feedback archive](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/feedback%20from%20week%209%20standup) |
| Interview Round 1 | Six participants, newcomers and supporters | [interviewround1.md](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md) |
| Interview Round 2 | Three participants, coworkers and a supervisor | [interviewround2.md](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround2.md) |
| Prototype evaluation | Week 8 test sessions and findings | [Prototype overview](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md) |
| Tradeshow materials | Posters and promotional media | [/tradeshow](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/tradeshow) |

### Relevant course readings

- Grudin, J. (1994). *Groupware and social dynamics: Eight challenges for developers*. *Communications of the ACM, 37*(1), 92–105. https://doi.org/10.1145/175222.175230
- Hollan, J., & Stornetta, S. (1992). *Beyond being there*. *Proceedings of CHI '92*, 119–125. https://doi.org/10.1145/142750.142769
- Houde, S., & Hill, C. (1997). *What do prototypes prototype?* In *Handbook of Human-Computer Interaction* (pp. 367–381). https://creativetech.mat.ucsb.edu/readings/Prototypes_prototype.pdf
- Greenberg, S., Fitzpatrick, G., Gutwin, C., & Kaplan, S. (2000). *Adapting the Locales Framework for heuristic evaluation of groupware*. *Australasian Journal of Information Systems, 7*(2). https://aisel.aisnet.org/ajis/vol7/iss2/13/
