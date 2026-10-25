# Academic Papers, Research, Sources and Insights

**Project:** Co-Lingo / BMO · **Domain:** Workplace onboarding and corporate jargon · **Team:** DECO3500 Team 5

Our literature covers two questions: why workplace language is a distinct problem from general English, and what happens when technology is introduced into a multilingual conversation.

## Academic Papers

### Workplace language as its own skill

**Roberts (2010)** describes migrant workers facing a *double socialisation*: they learn the language, and separately they learn the discourse and cultural practices of the workplace itself. Workers who do not pick up the second one carry a *linguistic penalty*, regardless of their general fluency.

> **What we took from it:** Our users may already speak English well. What they lack is the local, job-specific talk. This supported the move away from a language-learning product.

**Newton & Kusmierczyk (2011)** review workplace language programs and find that informal everyday talk is where work actually gets done, rather than formal presentations or written material.

> **What we took from it:** Design for real interactions like shift huddles and briefings, not lesson content.

**Eraut (2004)** shows that most workplace learning is informal, happening through doing the work, consulting colleagues and receiving feedback.

> **What we took from it:** Learning inside the shift is already how people operate. BMO should fit that pattern rather than add a separate study activity.

### The social cost of not understanding

**Neeley (2013)** studied a company that adopted English as its working language and found that non-native speakers experienced a loss of status. The anxiety and withdrawal she observed tracked how fluent people *felt*, not how fluent they actually were.

> **What we took from it:** Perceived exposure, not actual ability, drives people to stay quiet. This is the academic backing for the privacy tension in our own interviews, where newcomers described avoiding questions in front of managers.

### Technology in multilingual conversation

**Gao et al. (2015)** gave non-native speakers automated transcripts and bilingual dictionary support during group conversations, and also showed native speakers how those supports were being used. Both the support itself and the visibility of it changed behaviour.

> **What we took from it:** The closest existing work to Co-Lingo. Their intervention is screen-based and meeting-room bound, which is the gap a shared physical device is attempting to address.

**Li et al. (2023)** tested an agent that interrupted after long runs of native-speaker talk. Non-native speakers' share of the conversation rose from 12% to 17% and they found the agent helpful. Native speakers found it distracting.

> **What we took from it:** A direct warning about proactive interruption, and part of why we have been cautious about an always-listening, always-flagging robot. A tool that helps one participant at the cost of annoying everyone else may not survive in a real team.

### Where the literature challenged us

Eraut and Newton & Kusmierczyk both point to colleagues as the main mechanism of workplace learning. Our own formative feedback showed the same thing, with participants asking a person before using the robot. Taken together, this is an argument against a device that positions itself as the first place to go. The literature supports BMO as a bridge back into human conversation, not as a replacement for the colleague who would otherwise explain.

---

## Secondary research

We looked at the tools people currently use when they encounter an unfamiliar workplace phrase, and what each one does not do.

| Existing approach | What it does | Where it falls short for our users |
| --- | --- | --- |
| Dictionaries and translation tools | Literal word and phrase meanings | "Circle back" and "take ownership" describe workplace intentions, not their literal content. A correct translation can still leave the action unclear. |
| General-purpose AI assistants | Can explain jargon if asked a well-formed question | Requires opening an app, leaving the conversation and knowing what to ask. Our formative testing showed participants often did not know what they had missed. |
| AI meeting assistants and transcription tools | Capture and summarise whole meetings | Built around records rather than understanding in the moment. Capturing full meetings also raises consent and data concerns that a short jargon explanation does not require. |
| Asking a coworker | Accurate, context-aware, builds the relationship | Carries a social cost. Participants described not wanting to look unprepared, and the colleague is not always available after the meeting ends. |
| Workplace English courses | Structured language instruction | Separated from the work itself, and aimed at general fluency rather than the specific expressions a given company uses. |

Existing tools either sit outside the conversation or capture more than the task needs. The space we identified is a short, situated explanation that lets someone stay in the room and keep participating.

**Limitation:** we reviewed these tool categories rather than running a formal competitive analysis with recorded test sessions, so these are reasoned distinctions rather than measured ones.

---

## Sources

Our sources shaped the project in three stages.

**1. Narrowing the problem.** Roberts and Newton & Kusmierczyk moved us from "language learning for work", which tutor feedback had already flagged as too broad, toward the gap between general fluency and workplace discourse. This reframing made corporate jargon a researchable focus rather than a feature idea.

**2. Justifying the social framing.** Neeley and Eraut established that the problem is participation, not vocabulary. Neeley explains why people stay quiet; Eraut explains why the colleague relationship is worth protecting. Both fed into our ethical position that the tool should not turn someone's uncertainty into a visible label.

**3. Informing the interaction design.** Gao et al. and Li et al. are the two studies that tested something close to what we are building. Gao et al. showed that support tools change the behaviour of everyone in the room, not only the person using them. Li et al. showed that an interrupting agent helps the intended user and irritates the others. Both are evidence that we need to evaluate BMO's effect on the group, not only on the newcomer.

---

## Insight

| ID | Insight | Source |
| --- | --- | --- |
| **I1** | Fluency and participation are different problems. Someone can have the language and still not have access to the conversation. | Roberts (2010), Neeley (2013) |
| **I2** | The barrier to asking is social, not informational. Anxiety tracked perceived fluency rather than actual ability, and our participants described avoiding embarrassment. A tool that makes help visible may solve the information problem while worsening the social one. | Neeley (2013), Round 1 synthesis |
| **I3** | Colleagues are the existing system, and it mostly works. The opportunity is to reduce friction in that process, not route around it. | Eraut (2004), formative prototype feedback |
| **I4** | Interventions in a conversation affect everyone present. An evaluation that only asks the newcomer whether it helped will miss half the effect. | Li et al. (2023), Gao et al. (2015) |
| **I5** | More capture is not more help. Keeping the scope narrow is both a usability and an ethical decision. | Secondary research, [[Ethical-Considerations]] |

---

## Reference

Eraut, M. (2004). Informal learning in the workplace. *Studies in Continuing Education*, 26(2), 247–273. https://doi.org/10.1080/158037042000225245

Gao, G., Yamashita, N., Hautasaari, A. M. J., & Fussell, S. R. (2015). Improving multilingual collaboration by displaying how non-native speakers use automated transcripts and bilingual dictionaries. In *Proceedings of the 33rd Annual ACM Conference on Human Factors in Computing Systems* (pp. 3463–3472). ACM. https://doi.org/10.1145/2702123.2702498

Li, X., et al. (2023). Improving non-native speakers' participation with an automatic agent in multilingual groups. *Proceedings of the ACM on Human-Computer Interaction*, 7(GROUP). https://doi.org/10.1145/3567562

Neeley, T. (2013). Language matters: Status loss and achieved status distinctions in global organizations. *Organization Science*, 24(2), 476–497. https://doi.org/10.1287/orsc.1120.0739

Newton, J., & Kusmierczyk, E. (2011). Teaching second languages for the workplace. *Annual Review of Applied Linguistics*, 31, 74–92. https://doi.org/10.1017/S0267190511000080

Roberts, C. (2010). Language socialization in the workplace. *Annual Review of Applied Linguistics*, 30, 211–227. https://doi.org/10.1017/S0267190510000127

**Related pages:** [[Problem-and-Solution]] · [[Primary-User-Context-Research-Data-Collection-and-Analysis]] · [[Ethical-Considerations]] · [[Design-Process-Overview]]
