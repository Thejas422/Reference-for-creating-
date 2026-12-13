# Summary for Claude

**Research checked: 14 December 2026.** This document is an implementation-focused supplement to the repository's comprehensive CBT framework and CBT self-help/AI guide. It does not repeat their introductory explanations.

Build the CBT section as a **skills-and-access companion between professional visits**, not as an AI therapist. Keep the current “Right now, I'm…” finder, but make every skill short, optional, clearly named and matched to the situation. Distinguish practical task breakdown from clinical exposure; a “minimum day” and “recognise instead of compare” are useful app prompts, not validated standalone CBT protocols. Include stop/help guidance on every higher-risk skill.

Use clinician-established methods accurately: Clark–Wells for social anxiety, behavioural activation for low mood, structured problem solving for solvable problems, uncertainty-focused GAD work, adult-ADHD organisational strategies, CBT-I only with appropriate safeguards, and relapse-prevention planning. Do not blend these into one generic worksheet.

A useful course is eight brief modules, with one small practice between modules and optional human guidance. NICE describes guided self-help formats of about 5–7 brief sessions for GAD and 6–8 structured sessions for depression; a digital course should not pretend that those guideline formats validate this particular app. Do not use streak pressure, frequent sleep scores or repeated questionnaires as engagement mechanics.

For India, show verified human routes first: Tele-MANAS, iCALL and qualified professionals. Verify the RCI CRR status when a provider claims to be a clinical psychologist, and separately ask about protocol-specific CBT experience. Platform listings are discovery/payment routes, not proof of credentials or treatment quality.

For progress, prefer **PHQ-8 + GAD-7** at baseline and about every 2–4 weeks, only if the user finds them helpful. Keep a separate always-visible human-help route. Avoid embedding PHQ-9 item 9 in an unmonitored app. PSS-10, ASRS, WFIRS-S and ISI have different recall periods, permissions or purposes; they should not become a frequent battery.

**Non-negotiable boundary:** no diagnosis, medication advice, automated risk determination, trauma processing or unsupervised high-intensity exposure. The app records what a person reports; it does not infer cause, severity or treatment response.

---

**Scope and evidence labels**

This is a product-research document, not a clinical manual or personal treatment plan. It is written for a general student user; no personal clinical history is included. The repository's README and SAFETY_AND_PRIVACY_PRINCIPLES.md take precedence.

Evidence labels are practical summaries, not a formal GRADE assessment:
- **Strong:** supported by current clinical guidelines and/or several good systematic reviews and trials for the named indication.
- **Moderate:** supportive trials/reviews or guideline use, but limitations in population, comparison, certainty or generalisability.
- **Weak:** early, inconsistent, small or indirect evidence.
- **Expert opinion / design precaution:** sensible implementation advice or an app-created prompt without evidence as a standalone treatment.

“Strong” for a method does not mean that a short app exercise is equivalent to the full therapy protocol. Evidence specifically in Indian college students is more limited than adult international evidence. A row's source links support the named method; service facts and prices are snapshots, not efficacy evidence.

---

# A. Map of CBT methods and related approaches

| Method | What it is for and how it works | What practice looks like | Self-teach or therapist? | Evidence relevant to anxiety, ADHD or low mood in young adults |
|---|---|---|---|---|
| **Beckian cognitive therapy / standard CBT** | Aims to change the interaction between automatic thoughts, assumptions, emotions and behaviour. The person learns to identify a specific interpretation, examine evidence and test a more balanced response while also changing maintaining behaviours. | Five-area episode map; thought record; Socratic questions; behavioural experiment; agreed between-session practice. | Basic psychoeducation and thought records can be self-taught. A full disorder-specific course, formulation and treatment review are better with a trained CBT practitioner. | **Strong** for adult depression and several anxiety disorders; broad adult meta-analysis includes 375 RCTs, but quality and effects vary by condition. Student digital-CBT evidence is promising but heterogeneous. [Cuijpers et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12004241/) [College iCBT meta-analysis, 2026](https://doi.org/10.3389/fpsyg.2026.1745837) |
| **Exposure-based CBT / ERP** | Targets fear and avoidance by approaching a feared but objectively safe cue in a planned way, allowing new learning and reducing reliance on avoidance or rituals. ERP is a specialised OCD protocol in which exposure is paired with response prevention. | A clinician-informed hierarchy, planned practice, dropping a selected safety behaviour or ritual, recording what was predicted and learned. | Simple education is self-teachable. Clinician guidance is strongly preferred for panic/interoceptive exposure, OCD/ERP, trauma-related exposure, severe social anxiety or complex cases. Never use exposure to a real danger. | **Strong** for specific phobia, panic, social anxiety and OCD when the correct protocol is used; do not generalise across diagnoses. [NICE social anxiety](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) [Indian Psychiatric Society CBT guideline](https://doi.org/10.4103/psychiatry.IndianJPsychiatry_773_19) |
| **Behavioural experiments** | Test a belief or prediction in real life rather than relying only on verbal debate. The goal is new information and learning, not proving the person wrong. | Write prediction and confidence; plan a safe test; reduce a relevant safety behaviour only where appropriate; observe objectively; compare prediction with outcome; record learning. | Low-risk experiments can be self-guided. Experiments involving clinical exposure, panic sensations, trauma, OCD rituals or meaningful safety decisions need a clinician's plan. | **Strong as a component** of disorder-specific CBT; the evidence is for treatment packages, not every isolated experiment. [NICE social anxiety](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) |
| **Behavioural Activation (BA)** | Especially relevant to depression and withdrawal. It increases contact with meaningful activities and environmental reinforcement instead of waiting for motivation to appear first. | Monitor activity and mood; identify avoidance; schedule small pleasure, mastery, connection or values-based activities; review barriers and adjust. | Structured low-intensity BA can be self-help. Persistent or more severe depression, marked impairment or safety concerns require professional care. | **Strong** for depression; not simply a productivity technique. [NICE depression NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) [NHS depression treatment](https://www.nhs.uk/mental-health/conditions/depression-in-adults/treatment/) |
| **Problem-Solving Therapy (PST)** | Helps with a concrete, current and solvable problem. It distinguishes the problem from emotional reactions, generates options and turns one option into an action plan. | Define problem; identify controllable facts; brainstorm options; compare pros/cons; choose; schedule action; review outcome. | A basic worksheet can be self-taught. A practitioner helps when problems are complex, mood is very low or problem-solving becomes rumination. | **Moderate** as a structured intervention/component for depression and stress-related problems; strongest fit is practical solvable problems, not hypothetical worry. [NICE depression NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) [NHS problem-solving](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/problem-solving/) |
| **CBT for GAD / intolerance of uncertainty (IU)** | Addresses persistent, difficult-to-control worry, threat overestimation, beliefs about worry and the sense that uncertainty is intolerable. It helps distinguish solvable problems from hypothetical “what if” chains and reduces avoidance/reassurance. | Worry monitoring; worry tree; problem-solving; examine beliefs about worry; test the need for certainty; practise proportionate decisions with uncertainty. | Basic worry tools can be self-help. A full GAD protocol should be guided where symptoms are persistent, impairing or complex. | **Strong** for CBT for GAD; IU is a well-studied model/mechanism, but a single “uncertainty exercise” is not the full therapy. NICE allows structured unguided/guided self-help in selected cases. [NICE CG113](https://www.nice.org.uk/guidance/cg113/chapter/Recommendations) [Indian Psychiatric Society guideline](https://doi.org/10.4103/psychiatry.IndianJPsychiatry_773_19) |
| **Metacognitive Therapy (MCT)** | Focuses on how a person relates to thinking, including beliefs such as “worry protects me” or “I cannot control my thoughts”. It works on worry/rumination processes and attention rather than debating every thought's content. | Identify metacognitive beliefs; notice repetitive thinking; practise detached mindfulness/attention flexibility; test beliefs about the usefulness or danger of worry. | Do not present as a generic chatbot worksheet. A trained MCT practitioner is preferable; self-help information can explain the concepts. | **Moderate**: a meta-analysis found benefit, but studies have limitations and comparisons with other CBT vary. Predominantly adult evidence; young-adult and Indian data are less certain. [MCT meta-analysis](https://pubmed.ncbi.nlm.nih.gov/39692039/) |
| **Acceptance and Commitment Therapy (ACT)** | Builds psychological flexibility: notice thoughts and feelings without automatically obeying them, clarify values and take meaningful action while discomfort is present. It does not require eliminating anxiety first. | Defusion (“I notice I am having the thought…”); values clarification; present-moment attention; acceptance; small committed action. | Introductory skills can be self-taught. A full ACT intervention is best delivered by a trained practitioner for significant clinical problems. | **Moderate** for depression/anxiety; meta-analyses report promising effects, but certainty varies. It may complement CBT; do not call every values prompt “CBT”. [ACT meta-analysis](https://pubmed.ncbi.nlm.nih.gov/40885141/) |
| **Compassion-Focused Therapy (CFT)** | Particularly relevant to shame, harsh self-criticism and threat-based self-relating. It develops a more compassionate, steady response so that mistakes can be addressed without attacking the whole self. | Identify self-critical language; compassionate imagery or breathing; compassionate thought diary/letter; choose one caring but effective action. | Simple compassionate self-talk can be self-help. Deep shame, trauma or intense self-attack may need a trained therapist. | **Weak-to-moderate**: promising reductions in self-criticism and increases in self-soothing, but relatively few robust trials. [CFT meta-analysis](https://pubmed.ncbi.nlm.nih.gov/36172899/) [CCI self-compassion resources](https://www.cci.health.wa.gov.au/Resources/For-Clinicians/Self-Compassion) |
| **Mindfulness-Based Cognitive Therapy (MBCT)** | Combines mindfulness practice with cognitive understanding of recurrent depression. It helps people notice early rumination and mood shifts without automatically following the old cycle. | Regular guided mindfulness; noticing thoughts as events; body and breath awareness; relapse-prevention plan. Typically taught as a structured group/individual course, not just an occasional meditation prompt. | Introductory mindfulness is self-teachable. Formal MBCT is a structured course led by a trained MBCT teacher, especially for recurrent depression. | **Strong-to-moderate** for relapse prevention in recurrent depression; not established as a generic exam-stress intervention. [MBCT relapse meta-analysis](https://pubmed.ncbi.nlm.nih.gov/33035356/) [NICE NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) |
| **CBT for Insomnia (CBT-I)** | A structured treatment for persistent insomnia. It combines sleep scheduling, stimulus control, sleep-related cognitive work and other components; it is not merely sleep hygiene. | Sleep diary; stimulus-control rules; cognitive work on sleep worry; sleep restriction/compression only under an appropriate protocol; relapse plan. | Basic sleep education is self-help. Sleep restriction/compression and complex insomnia need a properly trained clinician/programme; do not have AI prescribe sleep windows. | **Strong** for chronic insomnia. VA/DoD recommends multicomponent CBT-I; sleep hygiene alone is not equivalent. [VA/DoD 2025 guideline](https://healthquality.va.gov/guidelines/CD/insomnia/I-OSA-CPG_2025-Guideline_final_20250915.pdf) |
| **Adult ADHD CBT — Safren model** | A structured adjunct for adults with diagnosed ADHD who continue to have functional difficulties. It addresses organisation, planning, distractibility and unhelpful thoughts that develop after repeated difficulties. | Calendar and task-list system; break tasks into steps; organise materials; distraction plan; adaptive thinking; optional procrastination module. | A few organisational supports can be self-taught and help many people. The full manualised programme is clinician-delivered; it is not an ADHD diagnostic tool or a replacement for the broader care plan. | **Moderate** as an adjunct for diagnosed adults; a key RCT studied 86 medication-treated adults with residual symptoms, so do not generalise it to undiagnosed students. [Safren et al. RCT](https://jamanetwork.com/journals/jama/fullarticle/186469) [Treatment description](https://pmc.ncbi.nlm.nih.gov/articles/PMC3874265/) |
| **Adult ADHD metacognitive therapy — Solanto model** | A structured programme targeting time management, organisation and planning for adults with ADHD. The emphasis is on external systems and repeated skills practice, not simply challenging negative thoughts. | Use one calendar and task list; prioritise; estimate time; break projects into steps; organise materials; review weekly. | Basic tools can be self-taught. The manualised group intervention is clinician-led; diagnosis and co-occurring conditions need assessment. | **Moderate** for functional ADHD symptoms in diagnosed adults; the original trial was a 12-week programme with 88 adults. [Solanto trial description](https://pmc.ncbi.nlm.nih.gov/articles/PMC3633586/) |
| **Social-anxiety CBT — Clark & Wells** | Targets fear of negative evaluation, self-focused attention, negative self-images, safety behaviours and post-event rumination. It trains attention outward and uses behavioural experiments to test feared social predictions. | Identify safety behaviours; shift attention to the conversation/task; planned experiments; video feedback and memory rescripting where appropriate; reduce pre-/post-event processing. | A workbook can explain the model. The full protocol should be delivered by a trained therapist; NICE specifies a substantial structured individual course, not a one-minute confidence tip. | **Strong** for social anxiety; NICE describes up to 14 sessions of about 90 minutes across roughly four months for the Clark–Wells model. [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) [CCI social-anxiety workbook](https://www.cci.health.wa.gov.au/resources/looking-after-yourself/social-anxiety) |
| **Unified Protocol (UP)** | A transdiagnostic CBT protocol for emotional disorders, focusing on emotion regulation, avoidance and emotion-driven behaviour shared across anxiety and depressive presentations. | Mindful emotion awareness; cognitive flexibility; identify emotion-driven avoidance; graded exposure/behavioural experiments; values-consistent action. | Conceptual education can be self-help. A full UP is structured treatment with a trained practitioner; do not make one generic app path equivalent to it. | **Moderate-to-strong** for adult emotional disorders; meta-analysis of 53 studies/6,705 participants reported meaningful effects, but heterogeneity and study quality matter. [UP meta-analysis](https://pubmed.ncbi.nlm.nih.gov/38228727/) |
| **Rumination-Focused CBT (RFCBT)** | Targets repetitive abstract self-focused thinking that maintains depression. It helps shift from “Why am I like this?” to concrete, process-focused questions and action. | Functional analysis of when rumination occurs; distinguish abstract evaluative thinking from concrete details; practise alternative behaviours and attention shifts. | A simple prompt can be self-help, but persistent rumination/recurrent depression is better assessed and treated with a trained clinician. | **Weak-to-moderate / developing**: a systematic review found promising results but calls for better, larger studies. [RFCBT systematic review](https://pubmed.ncbi.nlm.nih.gov/39691663/) |

**App interpretation:** A short skill inspired by a method is not the complete treatment. Display its scope honestly; full protocols require the right indication and competence.

---

# B. Skill check: fidelity, mistakes and safety

This table is for Claude/developer review, not polished in-app prose. “Evidence” refers to the underlying method; several short app prompts are adaptations rather than validated standalone interventions.

| App skill / check | Method-faithful key steps | Common mistakes to prevent | Stop / seek human help when… | Evidence |
|---|---|---|---|---|
| **Park a thought for a set worry time** | Notice and briefly capture the worry in a phrase; return to the current activity; use a planned short worry period (often 10–15 minutes) at a regular time; during that period decide whether there is a practical action or whether the concern is hypothetical uncertainty. Do not schedule it immediately before bed if it worsens sleep. | Trying to suppress the thought; writing a long essay; repeatedly checking the list; postponing an urgent practical task or safety issue. | Worry is uncontrollable, causes major impairment, or the exercise becomes compulsive. | **Moderate** as a self-help component for worry; NHS guidance. [NHS worry techniques](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/tackling-your-worries/) |
| **Rewrite a “should”** | Identify the rigid demand (“I must never make a mistake”); ask what it costs and what value/need it represents; turn it into a flexible preference or guideline (“I want to prepare well; mistakes are possible and manageable”); choose one action consistent with the flexible rule. | Replacing it with forced positivity; removing a real responsibility; arguing with oneself for a long time; turning every preference into a rule. | The rule is tied to severe self-harm, compulsions, eating restriction or overwhelming shame. | **Moderate** as a cognitive restructuring component; exact app shortcut is a simplification. [CCI perfectionism workbook](https://www.cci.health.wa.gov.au/Resources/Looking-After-Yourself/Perfectionism) [IPS CBT guideline](https://doi.org/10.4103/psychiatry.IndianJPsychiatry_773_19) |
| **Worry tree** | Ask: “Is this a current, concrete problem I can act on?” If yes, define one action, decide when/how, and do it. If no, label it hypothetical/uncertain, practise allowing uncertainty and gently return attention to the present. | Treating every worry as solvable; using the tree to dismiss real danger; generating endless branches; turning it into reassurance-seeking. | Worry dominates most days, sleep/functioning is substantially affected or there is a real safety/medical concern. | **Moderate** as a structured self-help technique, supported by NHS material; not a standalone GAD treatment. [NHS worry techniques](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/tackling-your-worries/) |
| **Concrete question for replaying the past** | Name the process (“I am replaying this”); shift from abstract “Why am I like this?” to concrete questions: “What happened, specifically? What was in my control? What did I do next? What one thing can I learn or do now?” Choose one action/lesson, then return to the present. | Re-litigating the whole event; demanding certainty about another person's thoughts; using analysis as punishment; forcing forgiveness or closure. | Replay is trauma-related, intrusive, worsening, or linked to severe depression/self-harm. | **Weak-to-moderate** for RFCBT as a full protocol; the short prompt is a low-risk adaptation. [RFCBT review](https://pubmed.ncbi.nlm.nih.gov/39691663/) |
| **Minimum day for low energy** | This is an app-created BA adaptation, not a validated named protocol. Let the user choose a flexible minimum: one basic-care action, one tiny responsibility/priority, and optionally one connection/pleasure/values action. Schedule realistically; record completion without grading the person. | Turning it into a mandatory checklist; setting a minimum that is still too large; equating inactivity with laziness; promising it will cure low mood. | Low energy or low mood is persistent, worsening, affects basic care or is accompanied by risk concerns. | **Moderate** for the BA principle; **expert opinion** for this exact three-part “minimum day” design. [NICE NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) |
| **Shrink the first step** | Define the task; identify the physical next action; remove ambiguity; prepare materials/cue; make the first action short and observable (e.g. open the report and write the heading); start, then decide whether to continue. | Shrinking it into a meaningless action without follow-through; using task breakdown to avoid a feared situation forever; setting an unrealistic timer. | The “task” is actually a clinical fear requiring exposure, or inability to start is part of persistent significant impairment. | **Moderate** as graded task assignment/executive support; specific micro-tool is a design adaptation. [Safren adult ADHD CBT description](https://pmc.ncbi.nlm.nih.gov/articles/PMC3874265/) [NICE NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) |
| **Slow breathing** | Offer a gentle, comfortable breath; avoid forcing deep breaths or long holds; a simple count can be used if it helps; practise briefly (e.g. around five minutes) while allowing normal breathing. Offer sensory grounding as an alternative. | Over-breathing, forceful deep breaths, breath-holding competitions, claiming it stops panic or must be done perfectly. | Dizziness, breathlessness, faintness, discomfort or increased panic occurs; stop and breathe normally/ground. New or severe physical symptoms need medical assessment. | **Moderate** as an arousal-regulation adjunct; not a stand-alone treatment for anxiety. [NHS breathing exercise](https://www.nhs.uk/mental-health/self-help/guides-tools-and-activities/breathing-exercises-for-stress/) |
| **Recognise instead of compare** | This is not a validated named CBT protocol. Prompt the user to notice a comparison, name the feeling/need, separate observable facts from assumptions, decide whether the comparison offers useful information, then choose a value-relevant next action. In a social interaction, external attention can be directed to the conversation/topic. | Invalidating real inequality; saying comparison is always irrational; using it to suppress emotion; comparing scores/streaks with other users. | Comparison is tied to eating/body-image harm, bullying, severe shame or escalating depression. | **Weak / expert opinion** for this exact micro-tool; external-attention training has stronger support within social-anxiety CBT. [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) |
| **Bedtime list for tomorrow** | Earlier in the evening, write a short list of tomorrow's key tasks and the first action for each; park unresolved tasks/worries; close the list and return to wind-down. Keep it brief. | Building a long productivity plan in bed; repeatedly reviewing it; using the list as a sleep-performance score. | Insomnia persists, daytime impairment is significant, or tracking/list-making increases sleep anxiety. | **Weak-to-moderate** as a simple coping aid; not CBT-I. [NHS sleep advice](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/how-to-fall-asleep-faster-and-sleep-better/) |
| **Small steps for avoidance** | Identify what is being avoided and why; distinguish a practical barrier from fear/uncertainty; for an overwhelming task, use graded task assignment; for a safe feared situation, exposure requires a suitable hierarchy and often clinician guidance. Review what was learned. | Calling every task a fear exposure; rushing intensity; exposing to real danger; using tiny steps to postpone indefinitely; dropping all safety precautions indiscriminately. | Exposure produces escalating distress, dissociation, risk, medical symptoms or concerns about OCD/trauma/panic. | **Strong** for properly delivered exposure in indicated disorders; **moderate** for simple task grading. [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) [IPS CBT guideline](https://doi.org/10.4103/psychiatry.IndianJPsychiatry_773_19) |
| **Crisis help** | Static page: state clearly that the app is not monitored and not an emergency service; offer immediate human contact, trusted person, nearest emergency department and local verified helplines. For India: Tele-MANAS 14416 / 1800-89-14416; 112 for immediate danger. | Asking the user to complete a chatbot worksheet first; claiming the app detects or assesses suicide risk; showing a number without country/date; implying Tele-MANAS guarantees ongoing CBT. | Always use the human pathway when someone says they may harm themselves/another person, cannot stay safe or is in immediate danger. Do not wait for a score. | **Strong** for the official service details, not a treatment; app design is a safety requirement. [DGHS Tele-MANAS](https://dghs.mohfw.gov.in/national-mental-health-programme.php) [India ERSS 112](https://www.mha.gov.in/emergency-response-support-system-erss) |
| **Thought record** | Situation; emotion/intensity; automatic thought/image; evidence supporting; evidence against or missing information; balanced alternative; re-rate emotion; decide a next action. Do not require a positive alternative. | Treating a thought as a fact; searching for perfect certainty; doing many records per day; using the worksheet as a rumination ritual. | The record increases distress, self-criticism or repetitive checking; the issue involves trauma or high-risk beliefs. | **Strong as a core CBT component**; app worksheet is educational, not therapy. [NHS thought record](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/thought-record/) |
| **Behavioural experiment** | State the belief and prediction; rate confidence; design one safe, observable test; identify any safety behaviour relevant to the prediction; carry it out; record what actually happened; compare outcome with prediction; write learning. | Designing an experiment that cannot disconfirm the belief; selective attention; unsafe tests; turning every interaction into a test of self-worth. | Experiment involves panic sensations, OCD, trauma, self-harm, medical risk or severe social anxiety without a clinician. | **Strong as a component** of disorder-specific CBT. [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) |
| **Structured problem-solving** | Define one problem; separate facts from assumptions; list options; weigh advantages/disadvantages; choose one feasible action; schedule it; review and modify. | Trying to solve uncontrollable uncertainty; analysing endlessly; generating too many options; ignoring practical constraints. | The problem is not solvable by the user alone, involves abuse/danger, or depression/anxiety prevents action. Seek human/practical support. | **Moderate** as a structured self-help/CBT component. [NHS problem-solving](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/problem-solving/) |
| **Perfectionism** | Identify the standard/rule; examine its usefulness and cost; distinguish healthy high standards from rigid self-worth rules; create a more flexible standard; test it through a planned behaviour (e.g. submit a reasonable draft rather than excessive checking); review learning. | Telling the person to lower all standards; treating conscientiousness as pathology; removing quality control; using “good enough” to ignore real requirements. | Severe compulsive checking, eating-disorder behaviours, disabling anxiety or major functional impairment. | **Moderate** for targeted CBT; CCI provides structured workbook modules. [CCI perfectionism resources](https://www.cci.health.wa.gov.au/Resources/Looking-After-Yourself/Perfectionism) |
| **Social anxiety: self-focused attention and safety behaviours** | Identify internal self-monitoring and safety behaviours; plan an appropriate experiment; shift attention outward to the conversation/task; reduce one safety behaviour at a time; where therapist-led, use video feedback and evaluate negative self-images; address pre-/post-event processing. | “Just be confident”; forcing a presentation; removing helpful accessibility supports; using AI to design a high-stakes exposure; reassurance that everyone likes the user. | Significant social avoidance, panic, severe shame or trauma; seek social-anxiety-trained CBT provider. | **Strong within Clark–Wells CBT**; NICE outlines the full protocol and session dose. [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) [CCI social anxiety](https://www.cci.health.wa.gov.au/resources/looking-after-yourself/social-anxiety) |
| **Self-compassion for self-criticism** | Notice self-attack; pause; use a compassionate-but-honest voice; ask what a supportive person would say; write a short compassionate response; choose one useful action. CCI modules also use compassionate imagery, thought diaries/letters and behaviour. | Forced affirmations; dismissing responsibility; treating compassion as indulgence; insisting that a person feel warmth immediately. | Compassion practice triggers trauma/shame or feels destabilising; offer alternative grounding and human help. | **Weak-to-moderate** for CFT/self-compassion interventions; useful as adjunct. [CCI self-compassion](https://www.cci.health.wa.gov.au/Resources/For-Clinicians/Self-Compassion) [CFT meta-analysis](https://pubmed.ncbi.nlm.nih.gov/36172899/) |
| **Weekly review** | Review what the user tried, what helped, barriers, changes in functioning and one adjustment for next week. Include rest/connection and realistic priorities. No compulsory score. | Turning review into a productivity audit; repeatedly re-planning; treating missed actions as character failure. | Weekly review becomes compulsive, self-critical or distressing; pause and simplify. | **Expert opinion / good implementation practice**; not a named standalone treatment protocol. |
| **Relapse-prevention plan** | Identify personal early warning signs and likely stressors; list skills that helped; write if–then responses and support contacts; decide when to contact a clinician; review after major transitions. A lapse is not failure. | Assuming symptoms will never recur; relying on a generic checklist; treating a worsening episode as something to manage alone. | Symptoms return strongly, persist, worsen or safety/function deteriorates: contact clinician rather than simply repeating app modules. | **Strong guideline support** as part of depression treatment/ending; app plan is only a user-owned aid. [NICE NG222 relapse prevention](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) |

---

# C. Learning path and digital-course design

## C1. How guided self-help and internet CBT courses are usually built

There is no single universal number of internet-CBT lessons. The format should follow the clinical protocol and target problem. Relevant guideline examples:

| Model | Typical structure | Human guidance | Source / evidence |
|---|---|---|---|
| NICE GAD non-facilitated self-help | Structured CBT-based material worked through systematically for at least 6 weeks, with minimal contact. | Minimal contact; not equivalent to therapist CBT. | [NICE CG113](https://www.nice.org.uk/guidance/cg113/chapter/Recommendations) — **Strong guideline** |
| NICE GAD guided self-help | 5–7 sessions, weekly or fortnightly, about 20–30 minutes each. | Trained practitioner reviews progress and supports use. | [NICE CG113](https://www.nice.org.uk/guidance/cg113/chapter/Recommendations) — **Strong guideline** |
| NICE less severe depression guided self-help | Usually 6–8 structured sessions, using CBT, BA, problem-solving or psychoeducation materials. | Trained practitioner facilitates completion and reviews progress/outcomes. | [NICE NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) — **Strong guideline** |
| WHO Step-by-Step | Five short digital modules, picture-based; around 15 minutes of weekly contact with a trained helper in the studied delivery model. | Human helper supports engagement; not full specialist therapy. | [WHO Step-by-Step 2026](https://www.who.int/news/item/17-06-2026-who-step-by-step-programme-recognized-as-a-promising-innovation-for-mental-health-in-humanitarian-settings) — **Moderate-to-strong**, but context-specific |
| Full therapist-led social-anxiety CBT | Clark–Wells protocol can involve up to 14 sessions of about 90 minutes over around 4 months. | Trained CBT therapist; session-based formulation, experiments and feedback. | [NICE CG159](https://www.nice.org.uk/guidance/cg159/chapter/recommendations) — **Strong guideline** |

### Recommended lesson design for this app

- A module should take about **10–20 minutes**, with a clear start/end and a “save and leave” option. This is a product recommendation, not an established clinical dose.
- Present one idea, one worked student example, one practice tool and one optional next step.
- Use plain language, short screens, audio/text choice and accessible formatting.
- Make the practice optional and user-selected; do not demand a long journal entry.
- Encourage practice in real contexts between modules, but let the user choose timing.
- Make it possible to revisit a skill without restarting the course.
- Use human guidance or clinician review where a condition-specific protocol requires it.
- Do not claim that an eight-week app course is a validated treatment or equivalent to the NICE/WHO programmes.

### Role of guidance

Guidance can:
- Clarify whether a skill fits the problem.
- Encourage completion without pressure.
- Help adapt practice when the user gets stuck.
- Notice worsening symptoms or safety concerns.
- Prevent misuse of a technique.
- Help decide when more intensive care is needed.

A chatbot is not the same as a trained human guide. It should not be labelled as such. The app can instead offer user-controlled appointment notes and a clear option to seek human support.

### Why people may drop out

A 2025 meta-analysis found similar average dropout/attrition for internet and face-to-face CBT (treatment dropout about 16.3% vs 12.0%; difference not significant). These are study averages, not individual predictions. Burden, poor fit, low energy, technology friction and insufficient support are plausible barriers. [2025 meta-analysis](https://pubmed.ncbi.nlm.nih.gov/40757987/) — **Moderate**.

Design: early value; pause/skip/resume; short practice; no long onboarding, escalating reminders or shame-based interpretation of non-completion. **Expert opinion.**

## C2. Prevent the app becoming another checking/pressure loop

| Risk | Safer design |
|---|---|
| Sleep-score worry / “orthosomnia” | Do not produce nightly grades, perfect-sleep targets or repeated sleep notifications. If sleep tracking is used, make it optional, show broad patterns only and let the user hide it. Stop tracking if it increases preoccupation. [Orthosomnia review, 2026](https://pubmed.ncbi.nlm.nih.gov/43103113/) — **Weak-to-moderate / emerging** |
| Streak pressure | Do not punish missed days or show broken streaks. Use “practice history” and “resume when ready”; explicitly say a missed day is normal. **Expert opinion / design precaution.** |
| Too many reminders | Default to off or very low frequency; let the user choose a time, snooze or disable. No escalating reminders and no guilt language. **Expert opinion / design precaution.** |
| Mood checking | No mandatory daily rating; avoid prompting repeated checks in response to every emotion. Allow free-form use. **Expert opinion / design precaution.** |
| Excessive questionnaires | Default to baseline and a modest review interval; do not display clinical scales as a game or daily score. **Expert opinion / measurement-based care.** |
| CBT worksheet becomes rumination | Limit to one selected episode and one next action; provide a “close this exercise” step. Offer grounding/activity instead of endless thought analysis. **Expert opinion grounded in CBT process models.** |
| Productivity shame | No leaderboards, social comparison, red failure labels or punitive zero days. Measure user-defined functional progress, not hours alone. **Expert opinion / design precaution.** |

App-based psychological interventions do not always report adverse effects adequately; a 2024 review found incomplete adverse-event reporting in many trials. A product should therefore provide stop/skip controls and record user-reported worsening rather than assuming self-help is harmless. [App adverse-event review](https://pubmed.ncbi.nlm.nih.gov/39695173/) — **Moderate concern about evidence/reporting gaps.**

## C3. Proposed eight-week educational course

This is an app learning sequence, not a validated treatment protocol. The user can enter at the module matching the current need. Exposure, ERP, CBT-I sleep restriction and disorder-specific treatment should not be generated as unsupervised plans.

| Week | Key ideas | Student-life example | One practice task |
|---|---|---|---|
| **1 — Notice the pattern** | Five-part CBT cycle; fact vs interpretation; trigger, emotion, body and behaviour; one chosen goal. | A difficult lecture triggers “I will never understand this subject”, then avoidance. | Complete one five-part cycle for a recent low-risk event. |
| **2 — Change behaviour gently** | Behavioural activation; avoidance and short-term relief; pleasure, mastery, connection and values. | Low mood leads to skipping a club and staying in the room. | Schedule one small meaningful activity and note what happened before/after. |
| **3 — Work with thoughts** | Automatic thoughts, “should” rules, thinking traps, evidence and balanced alternatives. | A correction on a lab report becomes “I am useless”. | Complete one thought record and choose one helpful next action. |
| **4 — Worry and uncertainty** | Worry tree; solvable vs hypothetical worry; worry time; tolerance of uncertainty. | Repeatedly imagining every possible exam result. | Use the worry tree once; take one practical action or park hypothetical worry until the planned window. |
| **5 — Start and solve** | Structured problem-solving; shrink the first step; implementation intentions; perfectionism and procrastination. | Avoids a project because the final report feels too large. | Define and complete one observable first step; review what made it easier/harder. |
| **6 — Social attention and comparison** | External vs self-focused attention; safety behaviours; social comparison; compassionate response to mistakes. | Replays a classroom question and assumes peers judged it. | Notice one comparison/self-monitoring episode; identify the observable facts and one outward-focus action. Do not prescribe a high-stakes exposure. |
| **7 — Support the basics** | Flexible routine, sleep opportunity, wind-down, movement, nourishment, recovery and digital boundaries. | Late-night study and notifications disrupt sleep before a practical exam. | Choose one low-burden routine anchor; avoid sleep scoring. |
| **8 — Keep what works** | Review, warning signs, stress-period plan, relapse prevention and how to get human CBT. | Exams cluster and previous avoidance returns. | Write a one-page if–then support plan with skills, practical contacts and a clinician question. |

Each week should contain: one short learning screen, one worked example, one micro-tool, one optional practice and a two-minute review. Allow more time or repeat weeks without implying failure. If there is worsening or significant impairment, pause the course and help the user access care.

---

# D. CBT by phone or online in India — current access check

**Service, app and publicly displayed price check: 14 December 2026.** Prices, hours, operators and service availability can change. Confirm at the official booking page before paying. A platform's availability is not evidence that its therapists are qualified in a particular CBT protocol.

## D1. Human support and referral

| Service | What it actually offers | Cost / access snapshot | Evidence / caution |
|---|---|---|---|
| **Tele-MANAS (Government of India)** | National tele-mental-health service, telephone support and referral pathways, with access to specialist/video consultation in the service network where indicated. It is not a guaranteed weekly CBT course. | Free; 24/7. Call **14416** or **1-800-89-14416**. Official [DGHS Tele-MANAS page](https://dghs.mohfw.gov.in/national-mental-health-programme.php). | **Strong for official existence/access details; not evidence of a specific CBT dose.** Reconfirm local language/service availability on call. |
| **iCALL (TISS)** | Human telephone and email counselling/support by trained counsellors; can be a route to support and signposting, not a promise of disorder-specific CBT. | Official site lists **022-25521111**, Mon–Sat 8am–9pm, and email **icall@tiss.edu**; email response information is on the FAQ. Free service. [iCALL](https://icallhelpline.org/) [FAQ](https://icallhelpline.org/faqs/) | **Strong for current service description; not a substitute for ongoing specialist therapy.** Recheck hours before publishing in-app. |
| **RCI-registered clinical psychologist** | A regulated professional category; the individual's actual CBT experience and specialisation still need checking. | Search the official [RCI CRR register](https://rciregistration.nic.in/rehabcouncil/Select_Search.jsp). Ask for current CRR number, category and valid/active status. | **Strong for registry verification.** RCI registration does not by itself prove competence in every CBT protocol. |
| **College/hospital psychology or psychiatry department** | May offer assessment, therapy, referral and follow-up. Availability varies by institution. | Contact the institution directly and ask about clinical psychology, CBT and appointment continuity. | **Expert opinion / access route.** Check qualifications, waiting time, fees and whether follow-up is possible. |

### How to check a provider's credentials

1. Ask for title, qualification, awarding institution and registration number.
2. If the person claims to be a **clinical psychologist**, verify name, category, CRR number and active status in the [RCI register](https://rciregistration.nic.in/rehabcouncil/Select_Search.jsp); request the current e-certificate if needed.
3. Check the role/qualification match via [RCI norms](https://rehabcouncil.nic.in/norms-guidelines/).
4. Ask which CBT protocol they use for the concern, their experience and supervision.
5. Ask how assessment, progress review and between-session support work.
6. “Counsellor”, “therapist” and “coach” are not synonyms for RCI-registered clinical psychologist; assess other qualifications separately.

**Credential note:** the RCI Clinical Psychologist category is part of the regulated Central Rehabilitation Register framework. Do not state that RCI registers every counsellor or every person who uses the word therapist. [RCI norms](https://rehabcouncil.nic.in/norms-guidelines/) [Mental Healthcare Act, 2017, India Code](https://www.indiacode.nic.in/bitstream/123456789/2249/1/A2017-10.pdf).

## D2. Indian platforms — what they offer and price snapshot

| Platform | Actual service observed | Public price snapshot checked 14 Dec 2026 | What to verify before choosing |
|---|---|---|---|
| **Amaha** | App/self-help plus online therapy and psychiatry; city-dependent in-person service. [Therapy](https://www.amahahealth.com/services/therapy/) | Example displayed: **₹1,500/50 min**; guidance call **₹199**; prices vary. | Check provider credentials, CBT experience, session length and cancellation terms. |
| **MindPeers** | Video/phone therapy; filters include language, specialty and modality. [Platform](https://www.mindpeers.co/blog/top-10-most-asked-questions-about-therapy-answered-by-experts?hs_amp=true) | A 2025 article said **from ₹500/session**; verify live checkout. | Verify the individual provider and CBT training. |
| **Manastha** | Chat/call/video therapy packages. [Individual therapy](https://manastha.com/services/individual-therapy) | Displayed: Essential 4 × 40 min, **₹1,112/session**; Prime 4 × 60 min, **₹1,749/session**. Recheck terms. | Verify therapist, qualifications, CBT training and refund/expiry rules. |
| **1to1help** | Phone/video counselling and employer EAP. [Online counselling](https://www.1to1help.com/solutions/online-counselling) | Displayed direct fee **₹2,000–₹3,000/session**; some EAP is employer-paid. | Confirm payment route, provider background and CBT competence. |
| **YourDOST** | App appointments by chat/audio/video, forums and self-help content. [Google Play](https://play.google.com/store/apps/details?id=com.yourdost.app.prod) | No single public rate verified; ask for current quote. | Not a CBT course by itself; verify the individual provider. |
| **Practo** | Directory/booking marketplace, not a CBT protocol. [Practo](https://www.practo.com/) | Fees vary by provider, city and format; psychiatrist fees are not psychologist CBT fees. | Check the individual provider's credentials and CBT experience. |

**Selection rule:** choose a named professional and treatment fit, not a brand. A platform may facilitate booking/payment but does not guarantee a clinical formulation, treatment quality, evidence-based protocol, RCI registration or continuity.

## D3. Apps and structured self-help resources still available

| App/resource | Current status and actual function | Cost / caution |
|---|---|---|
| **MindShift CBT** | Active app; current operator is **247 Labs Inc.**; originally developed with Anxiety Canada. Includes thought journal, coping cards, fear ladder and check-ins. [About](https://mindshiftcbt.com/about) [Play](https://play.google.com/store/apps/details?hl=en_CA&id=com.bstro.MindShift) | Listed free. Review [privacy policy](https://mindshiftcbt.com/privacy/) and data/analytics terms. |
| **Wysa** | Active AI coach and CBT/DBT-informed self-help; optional human support. Not automatically therapist-delivered CBT. [India listing](https://apps.apple.com/in/app/wysa-mental-wellbeing-ai/id1166585565) | Examples: **₹599/month**, **₹3,749/year** and therapy bundles; verify current price. Read [privacy policy](https://legal.wysa.io/privacy-policy). |
| **MindDoc** | Active tracker/self-care app; not a therapist or diagnostic tool. [Google Play](https://play.google.com/store/apps/details?gl=US&hl=en_IN&id=de.moodpath.android) [India App Store](https://apps.apple.com/in/app/minddoc-mental-health-support/id1052216403) | Free download with paid plans; one India listing showed **₹369/month** among options. Verify at purchase. |
| **Insomnia Coach** | Free VA app with a five-week self-guided CBT-I course and sleep diary. [Official page](https://mobile.va.gov/app/insomnia-coach) | Free. Complex sleep/medical conditions need clinician advice first. |
| **CBT-i Coach** | Free VA companion app intended for use alongside a CBT-I provider, not standalone self-care. [VA page](https://www.ptsd.va.gov/appvid/mobile/cbticoach_app_public.asp) | Free; use with provider. |
| **Mindfulness Coach** | Free VA mindfulness education/practice app; not CBT or a replacement for therapy. [VA page](https://mobile.va.gov/app/mindfulness-coach) | Free. |
| **CCI workbooks** | Free sequenced modules for worry, depression, social anxiety, perfectionism, self-compassion and procrastination. [CCI library](https://www.cci.health.wa.gov.au/Resources/Looking-After-Yourself) | Free; not local clinical care. |
| **NHS Every Mind Matters** | Free webpages for worry time/tree, problem-solving, breathing and sleep planning. [CBT skills](https://www.nhs.uk/every-mind-matters/mental-wellbeing-tips/self-help-cbt-techniques/) | Free; not a full guided course. |
| **WHO Doing What Matters** | Free illustrated guide to grounding, defusion, values and making room for difficult feelings. [WHO guide](https://www.who.int/publications/i/item/9789240003927) | Free; complementary stress skills. |

### Apps whose status has changed

- **Woebot consumer app:** retired on **30 June 2025**; no new consumer accounts and previous consumer access ended. Do not recommend old download pages or describe it as currently available. [Woebot official FAQ](https://woebothealth.com/faq/).
- **MindShift CBT:** do not copy older articles that describe Anxiety Canada as the current operator. Its current site/store identify 247 Labs Inc. as the current developer/operator; the original collaboration is historical. Check the current privacy policy and account terms. [MindShift About](https://mindshiftcbt.com/about) [Privacy](https://mindshiftcbt.com/privacy/).

**App evidence warning:** evidence for CBT as a treatment does not prove that every app labelled CBT is clinically validated. Check whether the exact app/program has published trials, what population was studied, whether it is guided, what outcome was measured and what data it collects.

## D4. Privacy cautions for India and app selection

Before entering mental-health or therapy content:
- Read the privacy policy and identify the legal entity/controller.
- Check where data are stored and which analytics/AI providers receive it.
- Check whether journal text, questionnaire scores, sleep logs or crisis disclosures are transmitted.
- Check retention, deletion and export; test whether account deletion removes associated content.
- Review whether content may be used for product analytics, model improvement or research.
- Avoid using social login or contact access unless needed.
- Do not put identifiable health records into the public GitHub research repo.
- Prefer local/offline storage for private journals when possible; protect the device with authentication and backups.
- Do not assume “anonymous”, “confidential” or “AI coach” means no data are processed.
- The app being built should collect the minimum data, explain every data flow and allow user-controlled export/deletion.

Sources: [Wysa privacy policy](https://legal.wysa.io/privacy-policy); [MindShift privacy policy](https://mindshiftcbt.com/privacy/); repository [Safety and Privacy Principles](SAFETY_AND_PRIVACY_PRINCIPLES.md). **Evidence: expert opinion / privacy-by-design requirement**, supported by the vendors' current disclosures.

---

# E. Progress checks and questionnaire choices

## E1. General rules

Questionnaires are **screening or symptom-monitoring tools**, not diagnoses, treatment decisions or a safety guarantee. Use the exact validated version and scoring instructions; do not rewrite items, change recall periods, invent cut-offs or compare scores from different versions.

Only include a measure when it answers a specific question. Too many scales can increase checking and make the app feel like an exam. Use the person's functional goals alongside any score.

## E2. Measure-by-measure check

| Measure | What it measures and recall | Free personal app use / official wording and scoring | Suggested frequency | Display and safety rules |
|---|---|---|---|---|
| **GAD-7** | 7 anxiety items, past **2 weeks**, total 0–21; bands are screening/severity descriptors, not diagnosis. | [PHQ Screeners](https://www.phqscreeners.com/select-screener) has exact wording/scoring; follow [Pfizer terms](https://www.pfizer.com/contact/faqs). Use unchanged under terms. | Baseline then every **2–4 weeks** if useful. | Show dated score neutrally; no diagnosis. No self-harm item. |
| **PHQ-8** | 8 depression items, past **2 weeks**, total 0–24; omits PHQ-9 item 9. | [PHQ Screeners](https://www.phqscreeners.com/select-screener); terms: [Pfizer FAQ](https://www.pfizer.com/contact/faqs). Use faithfully under terms. | Baseline then every **2–4 weeks** if useful. | Keep separate human-help access; low score does not prove safety. |
| **PHQ-9** | 9 depression items, past **2 weeks**, total 0–27; item 9 asks about death/self-harm thoughts. | [PHQ Screeners](https://www.phqscreeners.com/select-screener) and [Pfizer FAQ](https://www.pfizer.com/contact/faqs); do not embed item 9 without a human-response pathway. | Prefer **PHQ-8** in an unmonitored app. | Any non-zero item 9 requires timely human follow-up; score is not suicide-risk assessment. Zero does not prove safety. |
| **PSS-10** | 10 items, perceived stress over past **month**, total 0–40; no universal clinical cut-off. | Permissions via [CMU / ePROVIDE](https://www.cmu.edu/dietrich/psychology/stress-immunity-disease-lab/scales/index.html); confirm app rights first. | Monthly at most, if permitted. | Show raw score/trend only; not diagnostic. |
| **DASS-21** | 7 items each for depression, anxiety and stress, past **week**; double each subscale sum per manual. Not diagnostic. | [Official DASS site](https://dass.psy.unsw.edu.au/) says questionnaire is public domain; verify reproduction/translation/commercial terms. | Not needed with PHQ-8 + GAD-7; if chosen, monthly. | No self-harm item; redundant for minimal app. |
| **ASRS-6** | Adult ADHD symptom screener; cannot establish childhood onset, cross-setting impairment or exclude alternatives. | [Harvard ASRS site](https://www.hcp.med.harvard.edu/ncs/asrs.php); reproduce faithfully under terms. Full 18-item form has different terms. | Once as an assessment aid, not fortnightly. | Positive screen -> professional assessment, not diagnosis. |
| **WFIRS-S** | Functional impact across school/work, life skills, self-concept, social and other domains. | App reproduction rights unclear; [CADDRA form](https://www.caddra.ca/wp-content/uploads/WFIRS-S.pdf); seek rights-holder/ePROVIDE permission. | Exclude from initial app; clinician-directed if used. | Do not reproduce without permission. |
| **ISI** | 7 items on insomnia severity/impact, generally past two weeks; not a sleep diagnosis. | [ATS measure page](https://site.thoracic.org/assemblies/srn/sleep-related-questionnaires/isi) says permission is required. | Only for a specific persistent-insomnia purpose. | Avoid nightly scores; refer persistent/complex sleep problems. |

## E3. Minimal recommended set

For a small, private, self-management app:

1. **PHQ-8 + GAD-7** at baseline and approximately every 2–4 weeks, only if the user finds them helpful.
2. **One optional free-text functioning prompt** (e.g. “What has been easier or harder in daily life?”) instead of adding several overlapping scales.
3. A separate always-visible **human support/crisis page**. PHQ-8 intentionally does not ask the PHQ-9 item 9; this makes the page even more important.
4. Consider **ASRS-6 only once** if the person is preparing to discuss possible ADHD with a clinician. It is not a repeated outcome measure.
5. Do not add PSS-10, WFIRS-S or ISI until the app has a clear use case and permission/clinical oversight requirements are resolved.

Do not administer PHQ-8, GAD-7, DASS-21 and PSS-10 together just because they are available. Their content overlaps and repeated measurement can increase burden.

## E4. How to show change without causing worry

Use neutral labels and dates; allow trends to be hidden. Avoid health-status colours, badges, percentiles and worsening alerts. Do not infer diagnosis or cause from score changes. Offer a clinician-question summary, not extra prompts; allow measurement to pause.

## E5. Handling self-harm responses safely

**Preferred design:** Use PHQ-8 for routine app check-ins and keep crisis/help access independent of questionnaires.

If the app ever includes PHQ-9:
- Explain before starting that the questionnaire is not monitored by a clinician or emergency service.
- A non-zero answer to item 9 must not be silently stored as an ordinary data point.
- Display a clear immediate human-help prompt and trusted-person option; encourage prompt contact with the treating team.
- If the user says there is immediate danger, intent, a plan or inability to stay safe, display local emergency help (India: 112) and human crisis support (Tele-MANAS 14416 / 1800-89-14416); advise nearest emergency department/trusted person.
- Do not let an LLM decide risk from wording, score or a follow-up chat.
- Do not say that a zero answer means the person is safe.
- Do not leave a crisis response hidden behind a trend graph or appointment reminder.

**Evidence:** PHQ instruments are screening tools, not a full suicide-risk assessment. The app signposts to human support; it does not assess or monitor risk. [PHQ Screeners](https://www.phqscreeners.com/select-screener) [NICE NG222](https://www.nice.org.uk/guidance/ng222/chapter/Recommendations) — **Strong safety principle**.

---

# Implementation checklist for Claude

- [ ] Keep the “Right now, I'm…” finder, but add the correct method label and scope to each tool.
- [ ] Mark app-created shortcuts (“minimum day”, “recognise instead of compare”) as adaptations, not validated treatment protocols.
- [ ] Add a clear distinction between task breakdown and exposure.
- [ ] Do not provide DIY exposure hierarchies, ERP, trauma processing or sleep restriction.
- [ ] Keep crisis help static, current, local and reachable without entering a journal or chatbot.
- [ ] Add a short optional 8-week learning path; do not claim it is clinically validated.
- [ ] Use no punitive streaks, compulsory daily mood checks or sleep grades.
- [ ] Keep questionnaire set minimal; prefer PHQ-8 + GAD-7 and separate human-help access.
- [ ] Check PHQ, ASRS, PSS, DASS, WFIRS-S and ISI permissions before distribution.
- [ ] Display India service details with a last-verified date and a link to the official source.
- [ ] Let the user pause practice, tracking and reminders.
- [ ] Preserve user-controlled export/deletion and do not send private entries to an AI service by default.
- [ ] Do not add any personal records or medication information to this public repository.

**Current verification date for services, app status, store listings and prices: 14 December 2026. Recheck before release and whenever a user opens the India-access page.**
