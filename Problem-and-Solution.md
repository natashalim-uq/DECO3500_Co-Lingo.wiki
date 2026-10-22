<html>
<body>
<!--StartFragment--><h1>Problem and Solution</h1><p><strong>Co-Lingo / BMO</strong> — Making corporate jargon easier to understand during workplace onboarding.</p><h2>The problem is not simply “bad English”</h2><p>Imagine a new graduate in a team meeting. A colleague says: <strong>“Let's circle back after the QBR and send it by EOD.”</strong> The employee may understand the individual English words but still wonder: <em>What is a QBR? When is EOD? What am I actually expected to do?</em> Asking may feel awkward when everyone else has already moved on.</p><p>This is the design opportunity our team identified. <strong>Unfamiliar corporate jargon can limit participation even when a person is fluent in everyday English.</strong> The issue also affects people entering a new industry or company, not only people who speak English as an additional language. Communication depends on workplace conventions, the pace of discussion and social confidence—not just vocabulary.</p><p>Our research and critique identified three connected challenges:</p><ol start="1"><li><strong>Meaning depends on context:</strong> “circle back”, “take ownership” and “flag a blocker” describe workplace intentions, not their literal meanings.</li><li><strong>Clarification has a social cost:</strong> people may avoid questions when they fear interrupting or appearing inexperienced.</li><li><strong>Help must fit the moment:</strong> a long lesson or complicated menu interrupts work, while generic search results can miss the local meaning of a phrase.</li></ol><p>This focus follows the <a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/research/interviews"><span><span>interview evidence</span></span></a> and <a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/docs"><span><span>tutor feedback</span></span></a> that the earlier “language learning for work” idea was too broad.</p><h2>Our design question</h2><blockquote><p><strong>How might we help workplace newcomers understand unfamiliar corporate jargon quickly and confidently, so they can participate in conversations without replacing human interaction?</strong></p></blockquote><h2>Proposed response: meet BMO</h2><p><strong>BMO</strong> is the friendly, physical robot companion within Co-Lingo. The <strong>final agreed concept</strong> centres on its <strong>own on-device interface</strong>. When a newcomer encounters an unfamiliar corporate term, BMO presents an explanation in <strong>short, understandable language</strong>, preferably linked to the work situation.</p>&lt;details&gt;
&lt;summary&gt;&lt;strong&gt;Example of the intended explanation&lt;/strong&gt;&lt;/summary&gt;

<p><strong>Workplace phrase:</strong> “Let's circle back.”</p><p><strong>Plain-English meaning:</strong> “Let's return to this topic later and give an update.”</p><p><strong>In a meeting:</strong> You may be expected to discuss it again or report your progress later.</p><p><em>This is an illustrative explanation, not a verified screenshot or claim that the current build generates these exact words.</em></p>&lt;/details&gt;

<h3>What BMO is — and is not</h3><div><div><div>
Included in the current concept | Removed or outside the agreed scope
-- | --
A physical character/interface situated in a workplace | A separate phone application
Explaining corporate jargon in plain English | Automatic meeting notes, summaries and to-do lists
Examples relevant to meetings and onboarding | Full language courses, grammar teaching or proficiency grading
Support for newcomers and colleagues to understand each other | Replacing coworkers, managers or official workplace instructions

</div></div></div><p>The <a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/design/low-fidelity/Low-Fid%20Prototype.pdf"><span><span>low-fidelity app sketches</span></span></a> are <strong>earlier alternatives</strong>, not screenshots of the final BMO experience. Recording this distinction makes the design process more credible.</p><h2>Testing insight → design implication</h2><p>Our early simulation asked participants to follow a jargon-heavy team briefing. In the <a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md"><span><span>prototype-feedback record</span></span></a>, Liam explained that the meeting moved so quickly that it was difficult to know what to ask. The feedback challenged a passive question-answering interaction. Tom's session also suggested that a plain-language restatement could be useful. This supported our decision to prioritise <strong>simple, immediately recognisable explanations</strong> rather than broad training features.</p><p>It did <strong>not</strong> prove that every feature requested by testers should be built. For example, proactive microphone-based detection would introduce new consent and data risks; it is not automatically part of the narrowed final scope.</p><h2>Design success criteria</h2><p>To evaluate the final proof of concept we would ask whether a person unfamiliar with the jargon can <strong>(a)</strong> find or receive the relevant explanation, <strong>(b)</strong> describe the intended workplace action in their own words, <strong>(c)</strong> feel comfortable using BMO and <strong>(d)</strong> return to the conversation with a coworker. We should also observe whether the robot interrupts, distracts or changes how a colleague offers help.</p><p>This project is a <strong>proof of concept</strong>, not a validated commercial workplace system. The current repository does not yet contain a confirmed live deployment and final metrics; those must be added before claiming the above criteria have been achieved.</p><h2>References and navigation</h2><ul><li><a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md"><span><span>Round 1 interview evidence</span></span></a></li><li><a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround2.md"><span><span>Round 2 interview evidence</span></span></a></li><li><a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md"><span><span>Formative prototype evaluation</span></span></a></li><li><a href="https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design"><span><span>Early sketches and alternatives</span></span></a></li></ul><p><strong>Related pages:</strong> [[Primary-User-Context-Research-Data-Collection-and-Analysis]] · [[Ethical-Considerations]] · [[Prototype-Access-and-Instructions]] · [[Design-Process-Overview]]</p><!--EndFragment-->
</body>
</html>Problem and Solution
Co-Lingo / BMO — Making corporate jargon easier to understand during workplace onboarding.
The problem is not simply “bad English”
Imagine a new graduate in a team meeting. A colleague says: “Let's circle back after the QBR and send it by EOD.” The employee may understand the individual English words but still wonder: What is a QBR? When is EOD? What am I actually expected to do? Asking may feel awkward when everyone else has already moved on.

This is the design opportunity our team identified. Unfamiliar corporate jargon can limit participation even when a person is fluent in everyday English. The issue also affects people entering a new industry or company, not only people who speak English as an additional language. Communication depends on workplace conventions, the pace of discussion and social confidence—not just vocabulary.

Our research and critique identified three connected challenges:
1. Meaning depends on context: “circle back”, “take ownership” and “flag a blocker” describe workplace intentions, not their literal meanings.
2. Clarification has a social cost: people may avoid questions when they fear interrupting or appearing inexperienced.
3. Help must fit the moment: a long lesson or complicated menu interrupts work, while generic search results can miss the local meaning of a phrase.
This focus follows the [interview evidence](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/research/interviews) and [tutor feedback](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/docs) that the earlier “language learning for work” idea was too broad.
Our design question
How might we help workplace newcomers understand unfamiliar corporate jargon quickly and confidently, so they can participate in conversations without replacing human interaction?

Proposed response: meet BMO
BMO is the friendly, physical robot companion within Co-Lingo. The final agreed concept centres on its own on-device interface. When a newcomer encounters an unfamiliar corporate term, BMO presents an explanation in short, understandable language, preferably linked to the work situation.
<details>
<summary><strong>Example of the intended explanation</strong></summary>


Workplace phrase: “Let's circle back.”

Plain-English meaning: “Let's return to this topic later and give an update.”

In a meeting: You may be expected to discuss it again or report your progress later.

This is an illustrative explanation, not a verified screenshot or claim that the current build generates these exact words.
</details>

What BMO is — and is not
Included in the current concept	Removed or outside the agreed scope
A physical character/interface situated in a workplace	A separate phone application
Explaining corporate jargon in plain English	Automatic meeting notes, summaries and to-do lists
Examples relevant to meetings and onboarding	Full language courses, grammar teaching or proficiency grading
Support for newcomers and colleagues to understand each other	Replacing coworkers, managers or official workplace instructions


The interface's actual input method (touch, text, voice or demonstrated simulation) and its live technical implementation should be checked against the current prototype. We do not claim automatic conversation transcription or stored note-taking.
Why a physical robot rather than another dictionary?
A dictionary or translator can give definitions, and general-purpose AI can answer language questions. BMO is an interaction design experiment, not a claim that those technologies cannot define jargon. Its distinguishing proposition is the shared workplace situation: a visible, approachable companion that a newcomer and colleague can refer to as part of the same conversation. The aim is for the explanation to facilitate human-to-human understanding, not to become a substitute conversation.

This matters for DECO3500's social and mobile/contextual computing criteria:
- Social: BMO supports communication between at least two workplace participants. Its value is assessed by whether people understand one another and continue a conversation, not by how many terms one person memorises.
- Contextual/mobile: “Mobile” in this course is not limited to smartphones. A physical interactive device situated where work happens can be location- and situation-relevant. We must still demonstrate, rather than merely assert, that the prototype responds meaningfully to the work setting.
- Synchronous interaction: The explanation is relevant during or around a shared briefing. Earlier asynchronous review and phone-app features were explored, but are not part of the current feature promise.
Important qualification: A robot-shaped display that only replicates a standard chatbot would not automatically satisfy the social/contextual criteria. The exhibit needs an actual two-person interaction, grounded in the workplace task, to make the design contribution visible.
How the idea evolved
Stage	What we explored	Feedback/insight	Decision
1. Fashion concepts	Social outfit-sharing and AI-assisted dressing	Limited differentiation and uncertain evidence for the chosen problem	Pivot to a more meaningful, researchable workplace interaction domain.
2. Workplace language learning	General speaking practice, buddies and workplace simulations	Tutor feedback indicated the scope combined too many learning issues	Focus on understanding corporate jargon.
3. Robot + phone companion	A physical robot with proposed mobile learning, meeting support and phrase review	More features created complexity; testing raised questions about interruptions, privacy and what the robot uniquely adds	Explore and test the robot's core interaction first.
4. BMO — robot interface focus	Plain-English workplace jargon explanation through BMO's own interface	Latest team scope decision prioritised a clear, demonstrable interaction	Remove the phone app and meeting note/to-do features from the final description.


The [low-fidelity app sketches](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/design/low-fidelity/Low-Fid%20Prototype.pdf) are earlier alternatives, not screenshots of the final BMO experience. Recording this distinction makes the design process more credible.
Testing insight → design implication
Our early simulation asked participants to follow a jargon-heavy team briefing. In the [prototype-feedback record](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md), Liam explained that the meeting moved so quickly that it was difficult to know what to ask. The feedback challenged a passive question-answering interaction. Tom's session also suggested that a plain-language restatement could be useful. This supported our decision to prioritise simple, immediately recognisable explanations rather than broad training features.

It did not prove that every feature requested by testers should be built. For example, proactive microphone-based detection would introduce new consent and data risks; it is not automatically part of the narrowed final scope.
Design success criteria
To evaluate the final proof of concept we would ask whether a person unfamiliar with the jargon can (a) find or receive the relevant explanation, (b) describe the intended workplace action in their own words, (c) feel comfortable using BMO and (d) return to the conversation with a coworker. We should also observe whether the robot interrupts, distracts or changes how a colleague offers help.

This project is a proof of concept, not a validated commercial workplace system. The current repository does not yet contain a confirmed live deployment and final metrics; those must be added before claiming the above criteria have been achieved.
References and navigation
- [Round 1 interview evidence](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround1.md)
- [Round 2 interview evidence](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/research/interviews/interviewround2.md)
- [Formative prototype evaluation](https://github.com/natashalim-uq/DECO3500_Co-Lingo/blob/main/evaluation/prototype-2/Protoype_Overview.md)
- [Early sketches and alternatives](https://github.com/natashalim-uq/DECO3500_Co-Lingo/tree/main/design)
Related pages: [[Primary-User-Context-Research-Data-Collection-and-Analysis]] · [[Ethical-Considerations]] · [[Prototype-Access-and-Instructions]] · [[Design-Process-Overview]]