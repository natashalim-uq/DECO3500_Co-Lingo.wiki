**Project:** Co-Lingo / BMO · **Domain:** Workplace onboarding and corporate jargon · **Team:** DECO3500 Team 5

This page covers the published literature behind Co-Lingo and how it shaped the design. Our reading happened in two stages, because the project changed domain in Week 4. Everything from Weeks 2 and 3 belongs to an earlier fashion concept and is kept here as design history. The workplace language literature is what the final BMO concept rests on.

Our interviews, prototype testing and the analysis of them are on the [[Primary user Context research, data collection, analysis and Insights]] page. Full citations for everything named here are on the [[References]] page.

---

## Academic Papers

Our literature covers two questions: why workplace language is a distinct problem from general English, and what happens when technology is introduced into a conversation between people of different proficiencies. We also kept the papers from the abandoned fashion domain, because the reason they failed us is part of how we chose the second domain.

### Pre-pivot: smart dressing with AI for music events (Weeks 2 to 3)

Our first domain was AI-assisted outfit planning for concerts and music events. We read two ACM papers in this space.

**Baje et al. (2023)** propose *Chérie*, a mobile app combining AI outfit assistance with a 3D virtual wardrobe. **Wang and Sun (2024)** describe an AI and computer vision platform for wardrobe donation and exchange.

> **What we took from it:** Both papers describe single-user tools. Neither gave us a social or contextual mechanism to build on, and our own concepts kept collapsing into versions of apps that already exist, such as Stylebook and Whering. The research we could find was either about the AI pipeline or about consumer demographics, with very little about interaction between people. Combined with peer feedback that the audience was narrow and the business case weak, this is why we stopped in Week 4 rather than keep searching.

The useful lesson was about how we were searching. We had been looking for papers that supported a product idea we already had. In the second domain we reversed that and used the literature to define the problem first.

### Post-pivot: language learning for work proficiency (Week 4 onward)

#### Workplace language as its own skill

**Bachman and Clark (1987)** argue that language proficiency is multidimensional and that standardised measures do not capture the whole of it. A score reflects what the test was built to measure, which may not be the ability to communicate in a real situation.

> **What we took from it:** This is the oldest paper we used and the one that sets up the rest. If a proficiency score does not tell you whether someone can hold their own in a meeting, then a worker who passed their English requirement can still be stuck, and the pain point our users describe is real rather than a sign of poor preparation. It also ruled out a design direction, since our early app sketches tracked each word as new, practising, familiar or mastered.

**Roberts (2010)** describes migrant workers facing a *double socialisation*: they learn the language, and separately they learn the discourse and cultural practices of the workplace itself. Workers who do not pick up the second one carry a *linguistic penalty*, regardless of their general fluency.

> **What we took from it:** Our users may already speak English well. What they lack is the local, job-specific talk. This is the paper that moved the project from language learning to jargon.

**Newton and Kusmierczyk (2011)** review workplace language programs and find that informal everyday talk is where work actually gets done, rather than formal presentations or written material.

> **What we took from it:** Design for real interactions like briefings, handovers and stand-ups, not lesson content.

**Kirilova et al. (2024)** review Nordic workplace language programs and find that acquisition depends on workplace support, interaction and context rather than instruction alone. The review also records that workers often lack the confidence to ask questions, which means confusion goes unreported.

> **What we took from it:** The confidence finding became one of the two pillars of our problem statement. A worker who does not ask is invisible to their manager, so the problem does not get solved by itself.

**Eraut (2004)** shows that most workplace learning is informal, happening through doing the work, consulting colleagues and receiving feedback.

> **What we took from it:** Learning inside the shift is already how people operate. BMO should fit that pattern rather than add a separate study activity.

#### The social cost of not understanding

**Neeley (2013)** studied a company that adopted English as its working language and found that non-native speakers experienced a loss of status. The anxiety and withdrawal she observed tracked how fluent people *felt*, not how fluent they actually were.

> **What we took from it:** Perceived exposure, rather than actual ability, is what drives people to stay quiet. This is the academic backing for the privacy tension that appeared in our own interviews, where participants described not wanting to look unprepared in front of a manager.

#### Technology in multilingual conversation

**Gao et al. (2015)** gave non-native speakers automated transcripts and bilingual dictionary support during group conversations, and also showed native speakers how those supports were being used. Both the support itself and the visibility of it changed behaviour.

> **What we took from it:** The closest existing work to Co-Lingo, and the clearest evidence that a support tool is not neutral in a room. Their intervention is screen-based and meeting-room bound, which is the gap a situated physical device is attempting to address.

**Li et al. (2023)** tested an agent that interrupted after long runs of native-speaker talk. Non-native speakers' share of the conversation rose from 12% to 17% and they found the agent helpful. Native speakers found it distracting.

> **What we took from it:** A direct warning about proactive interruption, and part of why we have been cautious about an always-listening, always-flagging robot. A tool that helps one participant at the cost of annoying everyone else may not survive in a real team.

**Wang et al. (2026)** review twenty years of AI in language learning and find the research concentrated in formal educational settings, with informal and workplace contexts underrepresented.

> **What we took from it:** Support for the gap we are working in, and a limit on how much we can borrow. There is not a large body of evidence telling us what works for AI language support at work, so our design decisions rest more on our own research than we would like.

**Fung et al. (2025)** ran a replication study of robot-based language learning with students with dyslexia. Learners working with a humanoid robot showed significant gains in emotional engagement, cognitive engagement and intrinsic motivation, while the teacher-led control group showed no significant improvement. Proficiency in the robot group improved by 17.26%. The study was small, ran over five days and took place in a single educational context.

> **What we took from it:** The mechanism the authors credit is non-judgmental, learner-paced feedback, which is the same mechanism our interview participants described wanting. We use this paper to support the idea that a machine can be easier to ask than a person, not to claim measured learning gains for BMO.

### What the literature changed, and what it challenged

The post-pivot reading did three things to the project. Bachman and Clark, Roberts and Kirilova narrowed the problem from English to workplace discourse, which is the single most important move the project made. Neeley and Kirilova together explained why the problem is self-concealing, since the people affected are the least likely to raise it. Gao et al. and Li et al. told us that whatever we built would change the behaviour of everyone in the room, not just the user.

The literature also argued against part of our concept. Eraut, Newton and Kusmierczyk all identify colleagues as the main mechanism of workplace learning, and our own prototype testing showed participants asking a person before using the robot. A device that positions itself as the first place to go is working against the thing that already works. This is why we describe BMO as a bridge back into the conversation rather than a replacement for the colleague who would otherwise explain, and why "does the coworker's behaviour change" is on our evaluation list.

---

## Secondary research

We looked at the tools people currently use when they encounter an unfamiliar workplace phrase, and what each one does not do.

| Existing approach | What it does | Where it falls short for our users |
| --- | --- | --- |
| Dictionaries and translation tools | Literal word and phrase meanings | "Circle back" and "take ownership" describe workplace intentions, not their literal content. A correct translation can still leave the action unclear. |
| General-purpose AI assistants | Can explain jargon if asked a well-formed question | Requires opening an app, leaving the conversation and knowing what to ask. Our formative testing showed participants often did not know what they had missed. |
| AI meeting assistants and transcription tools | Capture and summarise whole meetings | Built around records rather than understanding in the moment. Capturing full meetings also raises consent and data concerns that a short jargon explanation does not require. |
| Language learning apps | Structured vocabulary and grammar practice | Individual study, mostly non-work content. Applying the language in a professional social setting is a separate skill that the app never touches. |
| Workplace English courses | Instruction tailored to work settings | Separated from the work itself, and aimed at general fluency rather than the specific expressions a given company uses. |
| Asking a coworker | Accurate, context-aware, builds the relationship | Carries a social cost. Participants described not wanting to look unprepared, and the colleague is not always available once the meeting ends. |
| Onboarding programs (mentoring, buddy systems) | Structured human support for newcomers | Depends on the mentor's availability and willingness, and puts the teaching burden on a colleague who has their own work. |

Two patterns came out of this. The first is that every existing tool sits either outside the conversation or outside the moment. A dictionary and a language app both require the person to already know what they missed and to go looking for it later, which the Liam session showed is exactly what people cannot do after a fast briefing. A meeting assistant is in the moment but solves a different problem, producing a record rather than an explanation. The second pattern is that the one tool that genuinely works, asking a colleague, is the one with a price attached, and the price is social rather than technical.

That shaped BMO in three ways. We kept the explanation short and situated, so it can be used without leaving the room or the conversation. We narrowed the scope to jargon rather than meeting capture, which keeps the data footprint small and makes the tool easier to explain to everyone in the room, as set out on the [[Ethical-Considerations]] page. And we designed around the colleague rather than past them, so the explanation hands the conversation back to the people having it. The research on onboarding programs also gave us a second beneficiary. If BMO absorbs some of the repetitive explaining, the colleague's support becomes less of an imposition, which is a benefit to the mentor as much as the newcomer.

---

## Sources

Our sources shaped the project in three stages.

**1. Narrowing the problem.** Bachman and Clark, Roberts, Newton and Kusmierczyk, and Kirilova et al. moved us from "language learning for work", which tutor and peer feedback had already flagged as too broad, toward the gap between general fluency and workplace discourse. Bachman and Clark gave us the reason a measurement-based product would not help, and the other three gave us the thing to build instead. Peers had asked whether we were teaching English or supporting communication, and this reading is what let us answer that question properly rather than just narrowing the audience.

**2. Justifying the social framing.** Neeley and Eraut established that the problem is participation rather than vocabulary. Neeley explains why people stay quiet, and Eraut explains why the colleague relationship is the thing worth protecting. Both fed into our ethical position that the tool should not turn someone's uncertainty into a visible label, and into the requirement that help stays discreet.

**3. Informing the interaction design.** Gao et al., Li et al. and Fung et al. are the three that tested something close to what we are building. Gao et al. showed that support tools change the behaviour of everyone present. Li et al. showed that an interrupting agent helps the intended user and irritates the others. Fung et al. showed that a non-judgmental machine can outperform a human instructor on engagement, which is the strongest available support for the "less scary than asking a coworker" response we got in testing.

Read together, these three stages explain why the final concept looks the way it does. The first stage set the content, meaning workplace phrases and intended meaning rather than vocabulary. The second set the manner, meaning discreet and non-labelling. The third set the limits, meaning that proactive interruption is a risk rather than a feature, and that the group matters as much as the individual. We should be clear that the published evidence supports these as design directions. None of it demonstrates that BMO works, and Wang et al. confirm there is not much published evidence about tools like ours in workplace settings at all.

The fashion sources belong to a different stage and are marked as design history on the [[References]] page. We keep them because the gap between what we found there and what we found in the second domain is part of our process. In the first domain we could not find research that told us anything about people interacting with each other, and in the second we found more than we could use.

---

## Insight

| ID | Insight | Source |
| --- | --- | --- |
| **I1** | Fluency and participation are different problems. Someone can have the language, and the test score to prove it, and still not have access to the conversation. | Bachman & Clark (1987), Roberts (2010), Neeley (2013) |
| **I2** | The barrier to asking is social rather than informational. Anxiety tracked perceived fluency rather than actual ability, and our own participants described avoiding embarrassment. A tool that makes help visible may solve the information problem while worsening the social one. | Neeley (2013), Kirilova et al. (2024), Round 1 synthesis |
| **I3** | Colleagues are the existing system, and it mostly works. The opportunity is to reduce friction in that process rather than route around it. | Eraut (2004), Newton & Kusmierczyk (2011), formative prototype feedback |
| **I4** | Interventions in a conversation affect everyone present. An evaluation that only asks the newcomer whether it helped will miss half the effect. | Li et al. (2023), Gao et al. (2015) |
| **I5** | A non-judgmental machine can be easier to ask than a person, and that is a real mechanism rather than a nice-to-have. | Fung et al. (2025), formative prototype feedback |
| **I6** | More capture is not more help. Keeping the scope narrow is both a usability and an ethical decision. | Secondary research, [[Ethical-Considerations]] |
| **I7** | A domain needs research about people, not just about technology. The fashion domain gave us papers about AI pipelines and spending data, and nothing about how people interact. | Baje et al. (2023), Wang & Sun (2024), pre-pivot concept review |

The insights pull in two directions, and holding both is the hardest part of this design. I2 and I5 say that the value of a machine is that it carries no social cost, which argues for making BMO private and discreet. I3 and I4 say that the colleague relationship is the thing that actually teaches people, and that anything we put in the room affects it, which argues for keeping BMO visible and shared so that asking becomes normal rather than hidden. Our own testing hit the same split, with one participant wanting the robot concealed and another wanting it openly present. We have not resolved this, and we do not think the literature resolves it either. What we have done is treat it as the central evaluation question rather than picking a side, which is why both the public and private conditions appear in our testing plan.

I1 and I7 are of a different kind. I1 is the reframing that made the project coherent, and everything else sits downstream of it. I7 is about our own process rather than the users, and it changed how we read for the second domain. Instead of looking for papers that endorsed an idea we liked, we looked for papers that described the situation we wanted to design for, and let the concept follow.

---

**Related pages:** [[References]] · [[Problem-and-Solution]] · [[Primary user Context research, data collection, analysis and Insights]] · [[Ethical-Considerations]] · [[Design-Process-Methods,-Activities-and-Outcomes]]
