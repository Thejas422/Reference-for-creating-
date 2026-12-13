# Comprehensive CBT Framework for Student Mental-Health and Daily-Functioning Support

**Document type:** Clinical-literature reference and product-design specification  
**Research review date:** 13 December 2026  
**Primary audience:** Claude and developers building the personal student-support system  
**Intended context:** A college student exposed to academic pressure, stress, anxiety, low mood, procrastination, executive-function difficulties, disrupted routines and lifestyle strain  
**Evidence scope:** Adult CBT literature, relevant young-adult/student research, clinical practice guidelines and public-health guidance

---

# 0. Critical scope, safety and intended use

## 0.1 What this document is for

This document is a detailed educational and technical reference for designing a system that helps a person understand CBT, practise selected low-risk CBT skills, organise daily functioning, monitor patterns and prepare for professional care.

It is **not** a clinical diagnosis, a personalised case formulation, a treatment prescription or proof that the user has depression, an anxiety disorder, GAD or ADHD. The presence of procrastination, concentration difficulty, fatigue, overthinking, irregular sleep or poor study consistency does not by itself establish a psychiatric diagnosis.

The system may support self-management and structured practice. It must not claim to independently treat, cure, diagnose or replace a clinician. Claude must not represent itself as a therapist or create the impression that a therapeutic relationship or professional duty of care exists.

## 0.2 The safe role for Claude

Claude may act as:
- A CBT education guide that explains evidence-based concepts.
- A structured reflection and worksheet assistant.
- A planning aid for manageable, user-selected behavioural experiments.
- A non-judgmental journal organiser.
- A study and executive-function support tool.
- A preparation assistant for appointments with a qualified clinician.
- A progress-review tool that reports observations without claiming causal or diagnostic conclusions.

Claude must not:
- Diagnose any mental-health or neurodevelopmental condition.
- Infer a diagnosis from medication names, app usage, journal content or questionnaire scores.
- Decide whether medication should be started, stopped, tapered, increased, decreased, combined or replaced.
- Advise changing a prescribed treatment or contradicting the treating clinician.
- Use unsupervised high-intensity exposure, trauma processing, interoceptive exposure, or exposure and response prevention for complex OCD presentations.
- Act as the sole suicide-risk assessor, crisis counsellor or emergency service.
- Present a checklist, app score, streak, activity graph or AI-generated formulation as clinical proof.
- Tell the user that distress is “just a thinking trap”, that their symptoms are their fault, or that discipline alone will solve a psychiatric condition.

When a problem is persistent, severe, complex, worsening or seriously affecting functioning, the system should encourage assessment by an appropriately qualified professional and support that process.

## 0.3 Medication and medical boundaries

Psychological skills can complement medical care. They do not establish whether a medication is needed or whether a symptom is a medication effect. Changes in appetite, sleep, energy, agitation, cognition, weight, mood or physical symptoms may have multiple causes, including illness, medication effects, stress, nutrition and sleep disruption. The system may help the user prepare a neutral timeline for their prescriber, but it must not interpret that timeline as a reason to alter treatment.

Do not present CBT as an alternative to necessary medical assessment or prescribed treatment. Do not imply that lifestyle changes or positive thinking can replace psychiatric care.

## 0.4 Evidence hierarchy used here

Prioritise evidence in this order:
1. Current, relevant clinical practice guidelines and government/WHO health guidance.
2. Systematic reviews and meta-analyses of randomised controlled trials.
3. Individual randomised controlled trials and well-designed prospective studies.
4. Clinical manuals and peer-reviewed descriptions of established treatment protocols.
5. Expert educational resources from recognised clinical organisations.
6. Product marketing, testimonials and unsystematic anecdotes only as low-confidence context.

A statistically significant average effect does not guarantee an effect for a particular person. A treatment can be effective on average and still be unsuitable for an individual. Effect sizes, comparator groups, baseline severity, attrition, follow-up, clinical significance and risk of bias all matter.

---

# 1. Executive overview

Cognitive behavioural therapy (CBT) is a family of structured psychological treatments that examine and change patterns linking situations, interpretations, emotions, physical responses and behaviour. It is not merely “thinking positively” or filling out thought records. Effective CBT normally uses:

- A collaborative relationship and shared goals.
- Assessment and an individualised formulation.
- Psychoeducation about a specific problem and its maintaining processes.
- Cognitive, behavioural and emotion-regulation skills chosen to match the formulation.
- In-session practice and real-world practice between sessions.
- Review of progress, barriers and adverse effects.
- A maintenance and relapse-prevention plan.

Important ideas for a student-support system:

1. **Function before labels.** Start with the person's actual difficulty—e.g. “I cannot begin assignments” or “I worry for hours before exams”—not an assumed diagnosis.
2. **Behaviour is as important as thought.** Avoidance, withdrawal, reassurance seeking, inactivity, poor sleep, unstructured time and environmental distraction can maintain distress even when a person understands their thoughts.
3. **Context matters.** Academic workload, deadlines, financial pressure, family expectations, peer comparison, social isolation, commute, hostel conditions, physical health and access to help are part of the formulation.
4. **ADHD support is not simply ordinary anxiety CBT.** It needs external organisation systems, time-awareness support, task decomposition, distraction management, planning and skills practice. ADHD diagnosis requires developmental and cross-setting assessment.
5. **Lifestyle supports treatment but does not replace it.** Sleep, physical activity, regular nourishment, social connection and predictable routines influence functioning and can be useful behavioural targets. They should not be framed as moral duties or cures.
6. **Self-help exists on a continuum.** Unguided self-help, guided self-help and therapist-delivered CBT are different levels of support. A digital product cannot perform the full clinical role of a therapist.
7. **Measure real-life functioning.** Grades or study hours alone are incomplete outcomes. Also consider attendance, self-care, sleep, relationships, distress, flexibility, recovery after setbacks and the ability to do meaningful activities.
8. **Keep interventions small and adaptable.** A useful tool reduces friction and shame; it does not create another demanding system that the person can fail at.

---

# PART I — FOUNDATIONS OF CBT

# 2. What CBT is and how it developed

## 2.1 Definition

CBT is a structured, goal-oriented psychological treatment based on the idea that cognitive processes (thoughts, beliefs, attention, interpretation), emotions, bodily responses and behaviour interact. A person's reaction to an event is influenced not only by the event itself but also by how they interpret it, what they feel physically and emotionally, and what they do next.

The purpose is not to deny real hardship or to blame the person for their symptoms. It is to identify changeable processes that maintain distress and to test more useful responses.

CBT is used in many different ways. There is no single CBT worksheet or universal protocol suitable for every condition. CBT for GAD is different from CBT for panic disorder, social anxiety, OCD, depression, insomnia, PTSD or ADHD-related executive-function problems.

## 2.2 Historical foundations and terminology

- **Behaviour therapy:** Developed from learning theory and research on conditioning, reinforcement and observable behaviour. It contributed exposure, activity scheduling, skills training and contingency-based approaches.
- **Cognitive therapy:** Associated particularly with Aaron T. Beck. It studies automatic thoughts, assumptions and core beliefs and how they influence emotional responses and behaviour.
- **Rational Emotive Behaviour Therapy (REBT):** Developed by Albert Ellis. It focuses on rigid demands, absolutistic beliefs and evaluative beliefs, and uses disputation and rational alternatives. REBT is related to the cognitive-behavioural family but has its own theory and language.
- **Modern CBT:** Integrates cognitive and behavioural methods, learning principles, clinical formulation and condition-specific protocols.
- **Third-wave and process-based developments:** Added greater emphasis on acceptance, mindfulness, values, metacognition, compassion, emotional regulation and the person's relationship to internal experiences.

The terms “first wave”, “second wave” and “third wave” are historical teaching labels, not a universally agreed classification. Therapies in these categories overlap. Not every therapy commonly grouped under “third wave” is simply a branch of standard Beckian CBT.

## 2.3 Core CBT assumptions

1. Thoughts are mental events, not automatically facts.
2. Emotions provide information, but an emotion alone does not prove a prediction is true.
3. Behaviour can maintain a problem through avoidance, withdrawal or reinforcement.
4. New learning often requires practice in real contexts, not only intellectual understanding.
5. The same event can affect different people differently because their learning histories, beliefs, resources and contexts differ.
6. Change should be collaborative and consistent with the person's goals and values.
7. CBT is a testable working model. The formulation should be revised if it does not explain the person's experience or predict useful intervention targets.

---

# 3. The CBT model: how problems are maintained

## 3.1 The five-area model

A widely used CBT map considers five interacting domains:

| Domain | What it includes | Student example |
|---|---|---|
| Situation / trigger | An external or internal event | A lecturer announces an exam date |
| Thoughts / images | Predictions, interpretations, memories, rules | “I am going to fail” |
| Emotions | Anxiety, shame, sadness, anger, guilt | Fear and shame |
| Physical sensations | Heart rate, tension, fatigue, stomach discomfort, restlessness | Tight chest and poor sleep |
| Behaviour | Actions, avoidance, checking, withdrawal, studying, reassurance | Avoids the subject and scrolls on the phone |

The model is reciprocal. A behaviour can change a thought or emotion; physical exhaustion can influence concentration; a thought can trigger anxiety; anxiety can make avoidance more likely.

A useful formulation does not assume that the thought is the only cause. It asks how all five domains interact in the specific episode.

## 3.2 ABC model

A simple model often used in CBT and REBT:

- **A — Activating event:** What happened?
- **B — Belief / interpretation:** What did the person tell themselves about it?
- **C — Consequence:** What emotional, physical and behavioural consequences followed?

Example:
- A: Assignment feedback contains several corrections.
- B: “This proves I am not capable.”
- C: Shame, anxiety, hiding the feedback, postponing the next assignment.

The task is not to pretend the feedback was positive. It is to distinguish the useful information (“these sections need revision”) from the global conclusion (“I am not capable”).

## 3.3 The 5 Ps formulation

For a more complete case formulation, consider:

1. **Presenting factors:** What difficulties are happening now?
2. **Predisposing factors:** What may have increased vulnerability over time (e.g. learning history, temperament, chronic stress, neurodevelopmental traits, longstanding beliefs, health factors)?
3. **Precipitating factors:** What changed around the time the difficulty became worse (e.g. exam period, conflict, illness, sleep disruption, transition to college)?
4. **Perpetuating factors:** What keeps the problem going now (e.g. avoidance, worry, inactivity, irregular sleep, reassurance, unclear workload, perfectionistic standards)?
5. **Protective factors:** What helps or could help (e.g. supportive relationships, strengths, treatment, interests, problem-solving skills, accessible services, meaningful goals)?

Predisposing factors are not destiny. The purpose is to understand the system, not assign blame.

## 3.4 A student-focused maintenance loop

Example: A student has several assignments and believes each must be excellent.

1. The workload feels large and uncertain.
2. The student predicts that imperfect work will expose inadequacy.
3. Anxiety and shame rise.
4. The student avoids opening the assignment, researches excessively, or waits to feel ready.
5. Avoidance provides immediate relief.
6. The deadline gets closer, increasing time pressure.
7. Rushed work confirms the belief “I cannot manage assignments”.
8. The next task feels even more threatening.

This illustrates **negative reinforcement**: avoidance is strengthened because it briefly removes distress. The short-term relief can create a long-term cost.

A useful CBT intervention may therefore target:
- Unrealistic standards and catastrophic predictions.
- The first step of the task.
- Environmental distractions.
- Avoidance and safety behaviours.
- Time estimation and planning.
- Emotional tolerance while beginning imperfectly.
- Review of what actually happened after starting.

## 3.5 Maintaining mechanisms that are often overlooked

### A. Avoidance and negative reinforcement
Avoidance reduces distress in the short term. That relief reinforces avoidance and prevents the person from learning that the feared outcome may be manageable or less likely than expected.

Examples:
- Skipping class because of fear of being questioned.
- Not opening the result portal.
- Avoiding an email from a lecturer.
- Waiting until the final hour because starting feels uncomfortable.

### B. Safety behaviours
Safety behaviours are actions used to prevent, hide or control a feared outcome. They may appear sensible but can prevent corrective learning.

Examples:
- Rehearsing a presentation excessively to avoid any possibility of imperfection.
- Constantly checking notes instead of engaging with a conversation.
- Asking for repeated reassurance that an assignment is good enough.
- Carrying out repeated checks of bodily symptoms.

Not every preparation or precaution is a safety behaviour. The question is whether the behaviour is proportionate and helpful, or whether it maintains fear and dependence.

### C. Worry and rumination
- **Worry** usually involves repeated future-oriented “what if” thinking.
- **Rumination** often involves repetitive past- or self-focused thinking, such as “Why am I like this?” or “What does this mistake say about me?”

Both can feel like problem solving while generating little action. A CBT approach distinguishes solvable problems from hypothetical uncertainty and shifts from repetitive analysis to a concrete step or a deliberate return of attention.

### D. Reassurance seeking and checking
Repeated reassurance can briefly lower anxiety but teach the brain that uncertainty is intolerable without another check. This is particularly relevant in health anxiety and OCD. The system must not feed endless reassurance loops.

### E. Attentional focus and interpretation bias
Anxious people may scan for threat, notice negative details and interpret ambiguous events as dangerous or socially critical. Attention training and behavioural experiments may be relevant in some protocols.

### F. Reduced positive reinforcement
When mood is low, people may stop doing activities that provide pleasure, achievement, connection or meaning. The resulting reduction in positive experiences can further lower mood. Behavioural activation targets this loop.

### G. Perfectionism and self-criticism
Rigid rules (“I must never make mistakes”) create fear of evaluation and avoidance. Self-criticism can be mistaken for motivation. CBT examines the costs and accuracy of those rules and builds flexible standards.

### H. Executive-function friction
Tasks may fail because the next step is unclear, materials are scattered, time is poorly estimated, working memory is overloaded or the environment is distracting. This is not necessarily a distorted thought. External structure and environmental changes may be more useful than cognitive reframing alone.

### I. Sleep, circadian rhythm and energy
Irregular sleep can worsen concentration, emotion regulation and stress tolerance. Conversely, anxiety and depression can disrupt sleep. The relationship is bidirectional; logs can identify patterns but cannot prove causation.

### J. Context and structural demands
Overloaded course schedules, unclear deadlines, financial stress, unsafe housing, discrimination, family demands, caregiving, illness and limited support can create or maintain distress. Therapy cannot solve every structural issue; practical advocacy, accommodations and environmental changes may be necessary.

---

# 4. What happens in well-delivered CBT?

CBT is a collaborative treatment process, not an AI questionnaire or a list of advice.

## 4.1 Assessment and engagement

A practitioner normally explores:
- The person's main concerns and what they want to change.
- Timeline, frequency, intensity and context of symptoms.
- The effect on study/work, relationships, sleep, self-care and daily functioning.
- Situations that trigger or worsen the problem.
- What the person thinks, feels physically and does in response.
- Past coping attempts and their short- and long-term effects.
- Relevant life events, developmental history, culture, environment and support.
- Physical health, sleep, prescribed medicines and substance use where relevant.
- Risk and safety concerns.
- The person's preferences, strengths and readiness to practise skills.

A good assessment does not rush to a label. It explores alternative explanations and co-occurring problems.

## 4.2 Shared formulation

The practitioner shares a tentative explanation of what may be maintaining the difficulty and checks whether it fits the person's experience.

A useful formulation:
- Is understandable to the person.
- Identifies specific maintaining cycles.
- Includes strengths and protective factors.
- Avoids blame.
- Leads to testable intervention targets.
- Can be revised when new information appears.

## 4.3 Collaborative goals

Goals should be specific and function-focused.

Weak goal: “Stop feeling anxious.”

More useful goals:
- Attend the next two lectures even if anxiety is present.
- Begin a written assignment for 15 minutes on three planned days.
- Reduce repeated reassurance checking.
- Re-establish a manageable sleep-wake routine.
- Practise a brief presentation with progressively less avoidance.

A goal should be chosen with the person, not imposed by an AI.

## 4.4 Session structure

A typical CBT session may include:
1. Brief check-in and review of significant changes.
2. Review of previous practice: what helped, what got in the way, what was learned.
3. Agree an agenda.
4. Work on one or two agreed problems using the formulation.
5. Practise a skill or behavioural task in the session.
6. Summarise the learning in the person's own words.
7. Agree between-session practice.
8. Review risk and treatment fit where clinically indicated.

The exact number and length of sessions depend on the protocol and clinical need. There is no universal session count for all CBT.

## 4.5 Guided discovery and Socratic dialogue

The therapist does not simply tell the person that a thought is distorted. They ask questions that help the person test their own interpretation.

Examples:
- What evidence supports this thought?
- What evidence is missing or points in another direction?
- Are you treating a possibility as a certainty?
- What else could explain the event?
- What would you conclude if a friend described the same situation?
- What could you do to test the prediction?
- What would be a balanced response that acknowledges the real difficulty?

The aim is not to convince the person of a positive belief. It is to develop a more accurate and flexible response.

## 4.6 Homework / between-session practice

Practice outside sessions is central because change must generalise to real situations. It may include:
- Completing one thought record.
- Trying a planned behavioural experiment.
- Scheduling a meaningful activity.
- Practising a new organisation system.
- Completing a manageable exposure task within a clinician-agreed plan.
- Recording worry or avoidance.
- Practising a sleep strategy from CBT-I.

Homework should be proportionate, clearly explained and jointly selected. It is not a test of obedience. If tasks are repeatedly not completed, investigate whether they are too large, unclear, poorly timed, irrelevant, threatening or inconsistent with the person's capacity.

## 4.7 Reviewing progress

Review both:
- **Symptoms:** anxiety, low mood, worry, avoidance, sleep or other relevant concerns.
- **Functioning:** attendance, task initiation, relationships, self-care, recovery after setbacks, participation and meaningful activity.

If there is no meaningful improvement, reassess the formulation, intervention fit, engagement barriers, co-occurring conditions, safety, environmental stressors and need for different or more intensive care. Do not simply tell the person to try harder.

## 4.8 Ending and relapse prevention

CBT should aim to make skills usable independently. The ending phase may include:
- Reviewing what changed and what remains difficult.
- Identifying early warning signs.
- Recognising high-risk contexts such as exam clusters or major transitions.
- Writing a coping and support plan.
- Planning how to respond to a setback without treating it as failure.
- Scheduling booster or follow-up support when clinically appropriate.

A lapse is not necessarily a relapse. A temporary bad day or return of anxiety does not erase learned skills.

---

# PART II — CBT FAMILIES, BRANCHES AND SPECIALISED APPROACHES

# 5. Main CBT families and related approaches

The terms below overlap, but each has a distinct emphasis. A product should not present them as one interchangeable method.

## 5.1 Traditional cognitive therapy / Beckian CBT

Main focus:
- Automatic thoughts.
- Intermediate beliefs, assumptions and rules.
- Core beliefs and schemas.
- Cognitive errors and biased interpretations.
- Behavioural patterns that maintain the problem.

Typical methods:
- Thought records.
- Evidence review.
- Socratic questioning.
- Behavioural experiments.
- Activity scheduling.
- Exposure where indicated.
- Skills practice and relapse prevention.

## 5.2 Behaviour therapy

Main focus:
- Learning history.
- Antecedents, behaviours and consequences.
- Reinforcement and avoidance.
- Exposure and skills learning.
- Changing environmental contingencies.

Important methods:
- Functional analysis.
- Exposure.
- Behavioural activation.
- Response prevention.
- Skills training.
- Reinforcement planning.

Behavioural methods are not “less psychological” than thought work. They often produce powerful learning because the person experiences a different outcome in real life.

## 5.3 Rational Emotive Behaviour Therapy (REBT)

REBT examines rigid demands and evaluative beliefs, such as:
- “I must succeed.”
- “Other people must approve of me.”
- “A mistake would be unbearable.”
- “Because I failed, I am worthless.”

It distinguishes preferences (“I strongly want to succeed”) from rigid demands (“I absolutely must succeed”). It uses cognitive, emotive and behavioural disputation. REBT is related to CBT but is not identical to Beckian cognitive therapy.

## 5.4 Behavioural Activation (BA)

BA is a structured treatment particularly relevant to depression. It focuses on how activity, avoidance and environmental reinforcement relate to mood.

It is not simply “keep busy”. It asks:
- Which activities have disappeared?
- What is the person avoiding?
- Which actions connect to pleasure, mastery, relationships or values?
- What small actions are realistic?
- What happens to mood and functioning after the activity?

The purpose is to increase meaningful contact with life, not to fill every minute or make productivity the measure of worth.

## 5.5 Problem-Solving Therapy (PST)

PST focuses on practical problems and problem-solving orientation:
1. Define a specific problem.
2. Identify facts and constraints.
3. Generate possible solutions.
4. Evaluate pros and cons.
5. Choose an achievable option.
6. Plan and implement.
7. Review outcome.

It is useful when a worry has a practical, solvable component. It is not a solution for every hypothetical worry or uncontrollable uncertainty.

## 5.6 Exposure-based CBT

Exposure helps a person approach a feared but objectively safe situation, sensation, image or memory under an appropriate treatment plan. It is designed to reduce avoidance and enable new learning.

Forms include:
- **In-vivo exposure:** Approaching real-world situations.
- **Imaginal exposure:** Working with feared images or memories in a planned protocol.
- **Interoceptive exposure:** Safely approaching feared bodily sensations in a clinically appropriate protocol.
- **Exposure and Response Prevention (ERP):** Approaching obsessive triggers while refraining from compulsive responses.

Exposure is not flooding, punishment or forcing the person to endure danger. It must be matched to the condition, severity, medical context and person's readiness. Complex exposure should be clinician-guided.

## 5.7 Unified Protocol / transdiagnostic CBT

Transdiagnostic approaches target processes shared across emotional disorders rather than treating every diagnostic label as unrelated.

Potential shared processes:
- Aversive reactions to emotions.
- Experiential avoidance.
- Emotion-driven behaviour.
- Cognitive inflexibility.
- Threat monitoring.
- Avoidance and safety behaviour.
- Difficulty tolerating uncertainty or distress.

The Unified Protocol is one structured treatment approach for emotional disorders. It includes mindful emotion awareness, cognitive flexibility, reducing emotion-driven avoidance and behavioural experiments/exposure. It is not a universal protocol for all psychiatric conditions.

A 2024 review of transdiagnostic CBT mechanisms describes CBT-specific skills (e.g. cognitive restructuring and behavioural activation), common therapeutic mechanisms (e.g. alliance and expectations) and psychopathology-related mechanisms (e.g. aversive reactivity and positive affect). The authors emphasise that mechanisms interact and are not fully settled scientifically.

## 5.8 Third-wave and process-oriented approaches

“Third wave” is an umbrella label; these interventions are related but not identical.

### Acceptance and Commitment Therapy (ACT)
- Teaches psychological flexibility.
- Uses acceptance, cognitive defusion, present-moment awareness, values clarification and committed action.
- Does not aim to eliminate every unwanted thought or feeling.
- Asks whether behaviour moves toward what matters despite discomfort.

Example: “I notice the thought that I will fail. I do not need to obey it; I can take the next value-aligned study step while anxiety is present.”

### Dialectical Behaviour Therapy (DBT)
- Developed for severe emotion dysregulation and originally tested extensively in borderline personality disorder.
- Core skills domains include mindfulness, distress tolerance, emotion regulation and interpersonal effectiveness.
- Full DBT is a structured, intensive treatment model with components such as individual therapy, skills training and between-session coaching arrangements.
- An app teaching selected DBT skills is not equivalent to full DBT.

### Mindfulness-Based Cognitive Therapy (MBCT)
- Combines mindfulness practices with cognitive therapy principles.
- Particularly studied for prevention of recurrent depression in people with a history of depression.
- Helps identify early signs of rumination and respond with present-moment awareness rather than automatic re-entry into depressive thinking.
- Not simply a general meditation app.

### Metacognitive Therapy (MCT)
- Focuses on beliefs about thinking and the processes that maintain distress.
- Examples: “Worry keeps me safe” or “If I start worrying, I cannot stop.”
- Addresses worry, rumination, attention and metacognitive beliefs rather than debating every thought's content.
- Evidence is developing and protocol choice is clinician-dependent.

### Compassion-Focused Therapy (CFT)
- Particularly relevant where shame, self-criticism and threat-based self-relating are prominent.
- Develops compassionate attention, self-soothing and a less hostile relationship with oneself.
- Compassion is not excusing harmful behaviour; it is a way to reduce shame-driven threat and support constructive action.

### Schema Therapy
- Often used for longstanding, rigid patterns and deeply rooted beliefs or interpersonal difficulties.
- Works with schemas, coping styles and emotional needs.
- More intensive and specialised than a basic self-help worksheet.
- Not automatically appropriate for ordinary exam stress.

## 5.9 Other specialised CBT-related treatments

| Approach | Main target | Important distinction |
|---|---|---|
| CBT for GAD | Chronic worry, uncertainty, threat beliefs, avoidance | Condition-specific protocol |
| CBT for panic disorder | Catastrophic interpretation of bodily sensations, fear of fear, avoidance | May include supervised interoceptive exposure |
| CBT for social anxiety | Fear of negative evaluation, self-focused attention, safety behaviours | Specific models include Clark–Wells and Heimberg |
| ERP for OCD | Obsessions and compulsions | Requires careful protocol; reassurance and ritual accommodation can maintain OCD |
| Trauma-focused CBT / CPT / Prolonged Exposure | PTSD and trauma-related symptoms | Specialist trauma treatment, not generic self-help |
| CBT-I | Chronic insomnia | Multicomponent insomnia treatment; sleep hygiene alone is insufficient |
| CBT for adult ADHD | Executive-function impairments and associated thoughts/emotions | Emphasises external systems, organisation, time, distractibility and adaptive thinking |
| CBASP | Chronic depression | A specialised approach that focuses on interpersonal consequences and situational analysis |
| CBT for health anxiety | Threat interpretation of health sensations, checking and reassurance | Must not dismiss genuine medical symptoms |
| CBT for eating disorders | Eating-related cognitions and behaviours | Specialist assessment and monitoring are essential |

EMDR is a recognised trauma-focused psychotherapy, but it is not simply another standard CBT worksheet or a direct branch of CBT. Interpersonal therapy (IPT) and psychodynamic therapy are also separate treatment families, even though they may be combined or sequenced in care.

---

# PART III — CONDITION-SPECIFIC CBT MODELS

# 6. CBT for depression

## 6.1 Depression is more than sadness

Depression can involve persistent low mood, loss of interest or pleasure, reduced energy, sleep or appetite changes, concentration difficulties, slowed or agitated behaviour, guilt, hopelessness and thoughts of death or self-harm. The exact presentation varies.

An app must not diagnose depression from a low mood entry, inactivity or questionnaire alone. Clinical assessment considers symptom pattern, duration, functional impairment, history, physical health, medications, substance use and possible alternative explanations, including bipolar-spectrum symptoms.

## 6.2 Beck's cognitive model and the negative triad

A common cognitive model describes negative beliefs about:
- The self: “I am worthless / incapable.”
- The world or current experience: “Nothing works; people will reject me.”
- The future: “Nothing will improve.”

These beliefs may influence attention, memory, interpretation and expectations. They can reinforce hopelessness and withdrawal. The negative triad is a model, not a required symptom checklist.

## 6.3 The behavioural depression cycle

1. Low energy or low mood develops.
2. Activities become effortful.
3. The person withdraws, postpones tasks or stops social contact.
4. There are fewer experiences of pleasure, achievement, mastery and connection.
5. The person experiences more guilt, isolation or loss of confidence.
6. Mood and motivation may decline further.

This helps explain why waiting until motivation returns may not be enough.

## 6.4 Behavioural Activation in practice

BA uses activity monitoring and planned action. A worksheet can capture:

| Dimension | Question |
|---|---|
| Activity | What did I do? |
| Context | When and with whom? |
| Mood before | How did I feel before? |
| Mood after | How did I feel afterwards? |
| Meaning | Did it provide pleasure, mastery, connection or values alignment? |
| Barrier | What made it harder? |
| Next step | What is a smaller or more supported version? |

Activity categories may include:
- Basic self-care.
- Academic activities.
- Physical movement.
- Social contact.
- Hobbies and creativity.
- Outdoor activities.
- Rest and recovery.
- Meaningful responsibilities.

Use graded task assignment:
- Break an activity into a small first step.
- Estimate effort realistically.
- Schedule it at a plausible time.
- Add support or environmental prompts.
- Review the result without judging the person.

**Avoid the productivity trap:** BA is about reconnecting with meaningful reinforcement. It is not a demand to study longer or fill every hour.

## 6.5 Cognitive work in depression

Potential targets:
- Global self-labelling (“I am a failure”).
- Overgeneralisation from one setback.
- Discounting achievements.
- Hopeless predictions.
- Excessive guilt and responsibility.
- Perfectionistic rules.
- Self-critical interpretations.

A balanced alternative must acknowledge actual difficulties. “I did not complete the assignment” may be factually true. “Therefore I am permanently incapable” is a broader conclusion that can be examined.

## 6.6 Rumination

Depressive rumination often looks like analysis but does not lead to action. Common examples:
- “Why did I become this way?”
- “Why can everyone else study?”
- “What if I have already ruined everything?”
- Repeated mental review of a mistake.

Possible responses:
- Notice and name rumination.
- Distinguish problem solving from repetitive self-analysis.
- Shift attention to a planned, concrete activity.
- Use an activity or thought log to identify triggers.
- Practise mindfulness or metacognitive skills where suitable.
- Address solvable problems separately.

Do not use “stop thinking about it” as the intervention.

## 6.7 Depression, energy and routine

CBT and BA may address:
- Irregular waking.
- Reduced daylight and movement.
- Skipped or irregular meals.
- Loss of social contact.
- Long periods in bed while awake.
- Avoidance of academic communication.
- Unstructured evenings.
- Disrupted study/recovery balance.

These behaviours are possible treatment targets, not evidence of laziness. Medical and psychiatric assessment remains important when symptoms are significant.

## 6.8 Chronic or recurrent depression

Longstanding depression may involve entrenched avoidance, rumination, interpersonal difficulties, self-criticism, low positive reinforcement and residual symptoms. A short generic self-help programme may not be enough. NICE recommends psychological treatment that addresses chronic depressive processes such as avoidance, rumination and interpersonal difficulties.

Relapse prevention should identify early warning signs, triggers, protective routines, support contacts and a plan for returning to care if symptoms worsen.

---

# 7. CBT for stress and academic pressure

## 7.1 Stress is not identical to an anxiety disorder

Stress is a response to demands or perceived demands. It may be acute, chronic, helpful in some contexts or harmful when excessive and prolonged. A student can experience substantial stress without meeting criteria for a psychiatric disorder.

A useful stress formulation considers:
- Demands and deadlines.
- Perceived control.
- Available time and resources.
- Sleep and health.
- Social support.
- Meaning and perceived consequences.
- Coping behaviours.
- Recovery opportunities.

It is important to distinguish:
- A solvable practical problem.
- A challenge requiring planning.
- A situation requiring support or negotiation.
- An uncertain future that cannot be solved by more worry.
- A clinical syndrome requiring assessment.

## 7.2 Academic stressors worth capturing

A student-focused system should ask about relevant context without assuming all categories apply:
- Exam clusters, internal assessments and semester deadlines.
- Difficult subjects or gaps in prerequisite knowledge.
- Unclear assignment instructions.
- Lab reports, projects, presentations and group work.
- Attendance or participation concerns.
- Competitive grades, scholarships and career uncertainty.
- Family expectations and comparison with peers.
- Financial pressure, part-time work or caregiving.
- Commuting, hostel conditions, noise and privacy.
- Language or communication pressure.
- Bullying, discrimination or interpersonal conflict.
- Sleep disruption, illness, nutrition and medication-related concerns to discuss with a clinician.
- Digital distraction and unbounded online work.
- Lack of recovery time.

## 7.3 Stress appraisal and coping

A practical CBT sequence:
1. Identify the stressor.
2. Separate facts from predictions.
3. Rate urgency and controllability.
4. Identify the smallest useful action.
5. Identify resources or people who can help.
6. Schedule a recovery activity.
7. Review whether the strategy reduced the problem or merely created temporary avoidance.

The system should avoid implying that every structural stressor can be solved by changing thoughts. Sometimes the correct intervention is renegotiating a deadline, seeking academic accommodation, asking a lecturer for clarification, talking to a trusted person or changing workload.

## 7.4 Worry versus problem-solving

| Question | If yes | Next step |
|---|---|---|
| Is there a concrete action available now? | Practical problem | Define the next action and when it will happen |
| Is the concern about a hypothetical future with no answer now? | Uncertainty-based worry | Practise uncertainty tolerance and return attention to the present task |
| Is the problem too large to start? | Overwhelm | Break it into small steps and identify support |
| Is the worry repeated despite having a plan? | Rumination / reassurance loop possible | Stop re-solving; follow the plan and review at a set time |

## 7.5 WHO stress-management skills

WHO's *Doing What Matters in Times of Stress* teaches skills including:
- Grounding and attention to the present.
- Noticing and unhooking from unhelpful thoughts.
- Making room for difficult feelings.
- Acting in line with personal values.
- Treating oneself with kindness.
- Practising briefly and consistently.

This is a useful complementary resource. It is not identical to a full disorder-specific CBT protocol.

---

# 8. CBT for Generalised Anxiety Disorder (GAD)

## 8.1 What GAD-oriented CBT targets

GAD involves persistent, excessive worry across several areas of life, difficulty controlling worry and associated distress or impairment. It requires clinical assessment; a person worrying about exams alone does not automatically have GAD.

The CBT model often examines:
- Overestimation of threat or likelihood of harm.
- Underestimation of coping ability.
- Intolerance of uncertainty.
- Positive beliefs about worry (“worry keeps me prepared”).
- Negative beliefs about worry (“worry will destroy my mind”).
- Cognitive avoidance and suppression.
- Reassurance seeking, over-preparing and checking.
- Poor problem orientation.
- Physiological arousal and sleep disruption.

## 8.2 Intolerance of uncertainty

The person may feel that not knowing is itself dangerous. They may seek certainty before acting, over-research, check repeatedly or avoid decisions.

Intervention options:
- Identify where certainty is genuinely available and where it is not.
- Practise making proportionate decisions with incomplete information.
- Reduce redundant checking and reassurance when these maintain the cycle.
- Conduct planned behavioural experiments.
- Review actual ability to cope with uncertain outcomes.

Do not confuse uncertainty tolerance with recklessness. Real risks still require sensible planning.

## 8.3 Productive and unproductive worry

- **Productive concern:** A practical problem exists and a reasonable action can be taken.
- **Hypothetical worry:** Repeated “what if” scenarios without a current action that would resolve them.

The intervention should not try to solve every hypothetical branch. It may include scheduled worry time, attention shifting, cognitive work, behavioural experiments and uncertainty practice.

## 8.4 Common GAD CBT components

- Psychoeducation and shared formulation.
- Monitoring worry and triggers.
- Cognitive restructuring.
- Testing beliefs about the usefulness and dangerousness of worry.
- Problem-solving for practical issues.
- Exposure to uncertainty or worry, within an appropriate protocol.
- Reducing avoidance and excessive reassurance.
- Relaxation or mindfulness as optional arousal-management tools.
- Relapse-prevention planning.

Indian Psychiatric Society guidance discusses multiple GAD models including intolerance of uncertainty, metacognitive, avoidance, emotion dysregulation and acceptance-based models. NICE describes low-intensity CBT self-help for selected presentations and high-intensity CBT by trained practitioners when indicated.

---

# 9. CBT for anxiety beyond GAD

## 9.1 Panic disorder

Panic-focused CBT often addresses:
- Catastrophic interpretation of bodily sensations.
- Fear of fear and anticipatory anxiety.
- Avoidance and safety behaviours.
- Attention to bodily sensations.
- Misinterpretation of normal physiological arousal.

A common cycle:
1. A bodily sensation occurs.
2. The person interprets it as dangerous.
3. Anxiety increases arousal.
4. The stronger sensation appears to confirm danger.
5. The person avoids, escapes or seeks reassurance.
6. Fear of recurrence becomes stronger.

Treatment may include psychoeducation, cognitive restructuring, interoceptive exposure and graded in-vivo exposure. Interoceptive exposure can involve deliberately creating feared sensations and must be adapted to medical history and the relevant clinical protocol. It must not be improvised by a chatbot.

## 9.2 Social anxiety

Social anxiety may involve:
- Fear of negative evaluation.
- Self-focused attention.
- Negative mental images of how one appears.
- Safety behaviours.
- Avoidance.
- Pre-event worry and post-event rumination.

Student examples:
- Avoiding asking questions.
- Avoiding presentations or group discussions.
- Rehearsing every sentence excessively.
- Monitoring voice, face or body.
- Reviewing a conversation for hours afterwards.

Evidence-based approaches such as the Clark–Wells model can include attention training, behavioural experiments, dropping safety behaviours, video feedback, work on core beliefs and reducing pre-/post-event processing. NICE recommends disorder-specific individual CBT rather than assuming generic relaxation or confidence tips are enough.

## 9.3 Specific phobias

Treatment often centres on graded exposure to the feared object or situation. A generic chatbot should not select exposure intensity without a proper assessment. Real danger must never be reclassified as a safe exposure opportunity.

## 9.4 Health anxiety

The cycle may involve noticing a sensation, interpreting it as illness, checking symptoms online, seeking reassurance and briefly feeling relieved before doubt returns.

CBT may address:
- Threat interpretation.
- Body checking.
- Repeated searches.
- Reassurance seeking.
- Avoidance of normal activity.
- Tolerance of uncertainty.

The system must not dismiss physical symptoms as anxiety. New, severe or concerning symptoms require appropriate medical evaluation.

## 9.5 OCD and ERP

OCD commonly involves obsessions (intrusive thoughts, images or urges) and compulsions (visible or mental rituals used to reduce distress or prevent feared outcomes). ERP involves planned exposure to triggers and response prevention.

Important rules:
- Do not repeatedly reassure the user that the feared event cannot happen.
- Do not participate in rituals or supply certainty on demand.
- Do not design DIY ERP for complex, severe or high-risk presentations.
- Refer to a clinician trained in OCD and ERP.
- The app may explain the concept and help prepare questions for the clinician.

---

# 10. CBT for ADHD-related difficulties in adults

## 10.1 First distinction: ADHD is not the same as procrastination

ADHD is a neurodevelopmental condition with a developmental history. A person may have attention, organisation or time-management difficulties for several reasons, including:
- ADHD.
- Anxiety or depression.
- Chronic stress or overload.
- Poor sleep or circadian disruption.
- Medical conditions.
- Medication or substance effects.
- Learning difficulties.
- An environment with too many competing demands.

ADHD diagnosis requires a comprehensive professional assessment. Symptoms must have begun in childhood, persist over time, occur across more than one setting and cause meaningful impairment. Stress, sleep disorders, anxiety and depression can produce similar symptoms. A self-report scale or AI conversation cannot diagnose ADHD.

## 10.2 What CBT for adult ADHD is designed to do

CBT for ADHD generally does not aim to “train away” the entire neurodevelopmental condition. It targets functional impairments and the secondary emotional consequences that may develop over time.

Core targets:
- Organisation and planning.
- Time awareness and time estimation.
- Prioritising.
- Task initiation and completion.
- Distractibility management.
- Forgetfulness and working-memory compensation.
- Procrastination.
- Problem-solving.
- Adaptive thinking and self-efficacy.
- Frustration, emotional regulation and self-criticism.

## 10.3 Common adult ADHD CBT modules

A frequently cited modular approach includes:

### Module 1: Psychoeducation and organisation/planning
- Explain ADHD and the CBT model.
- Create one reliable calendar system.
- Create one task-list system.
- Use external reminders rather than relying on memory.
- Prioritise.
- Break large tasks into manageable steps.
- Organise physical and digital materials.
- Review the system regularly.

### Module 2: Coping with distractibility
- Identify internal and external distractions.
- Use a capture sheet for distracting thoughts.
- Prepare a low-distraction workspace.
- Reduce unnecessary notifications.
- Use a visible “current task” cue.
- Return to the task without self-criticism after distraction.
- Use planned breaks and movement.

### Module 3: Adaptive thinking
- Identify beliefs developed after repeated difficulty (“I never finish anything”).
- Challenge hopelessness and global self-judgement.
- Develop realistic self-talk.
- Separate a symptom-related difficulty from personal worth.
- Use cognitive skills to support action, not to deny real functional problems.

### Optional module: Procrastination
- Identify the task and the emotion associated with it.
- Reduce ambiguity.
- Choose a very small start.
- Make the next action observable.
- Schedule a specific time and place.
- Use accountability or body doubling if useful.
- Review what interrupted the attempt.

### Optional module: Support and communication
- With the person's consent, involve a supportive partner, family member or trusted person in practical systems.
- Do not assume family involvement is safe or wanted.
- Support must not become surveillance, coercion or punishment.

A systematic review and network meta-analysis of 43 trials (3,817 participants) found evidence supporting CBT, behavioural and third-wave approaches for ADHD symptoms; organisational strategies and third-wave components were promising, while problem-solving techniques were associated with reduced inattention. The authors noted variation across components and study limitations. A newer 2026 meta-analysis of 14 adult ADHD RCTs reported improvements in core symptoms and executive function, but this remains a developing evidence base and does not make CBT a replacement for a complete ADHD care plan.

## 10.4 ADHD requires environmental modification

The NICE adult ADHD guidance recommends a comprehensive, shared plan that considers psychological, behavioural, educational/occupational needs, sleep, goals and coexisting conditions. When non-pharmacological treatment is indicated, it recommends a structured supportive psychological intervention focused on ADHD and regular follow-up; this may include elements or a full course of CBT.

Useful environmental supports:
- Calendar visible in one place.
- One trusted task inbox.
- Short, written next actions.
- Materials prepared before a study session.
- Timers and external time cues.
- Predictable study locations.
- Reduced notification noise.
- Body doubling or agreed accountability.
- Accessible checklists.
- A plan for restarting after interruption.
- Deadlines broken into earlier checkpoints.

These supports can also help people without ADHD. Their usefulness does not prove a diagnosis.

## 10.5 ADHD and shame

Repeated missed deadlines can create a cycle:
- Difficulty with planning or time estimation.
- Missed task.
- Criticism or disappointment.
- Shame and global self-judgement.
- Avoidance of the task.
- Further impairment.

CBT should address both the practical executive-function problem and the emotional beliefs that follow it. The system should never treat shame as a motivational technique.

## 10.6 ADHD medication and psychological treatment

CBT may be used alone in selected circumstances or alongside other ADHD treatment. Medication decisions, eligibility, effectiveness, side effects and dose adjustments belong to the prescribing clinician. CBT is not a substitute for ADHD diagnostic care or a reason to change medication without medical review.

---

# 11. Procrastination, perfectionism and task avoidance

## 11.1 Procrastination is often emotion regulation, not laziness

A person may delay a task to escape:
- Boredom.
- Uncertainty.
- Fear of failure.
- Shame.
- Fear of evaluation.
- Frustration.
- A task that feels too large.
- Low confidence in the first step.
- Difficulty switching from a rewarding activity.

The immediate relief reinforces delay, even when the long-term result is worse.

## 11.2 Functional analysis

For a postponed task, record:

| Element | Prompt |
|---|---|
| Task | What exactly is being postponed? |
| Trigger | When does the delay usually begin? |
| Prediction | What do I expect will happen if I start? |
| Emotion | What feeling appears? |
| Avoidance behaviour | What do I do instead? |
| Immediate payoff | What discomfort disappears temporarily? |
| Long-term cost | What happens later? |
| Small alternative | What could I do for 5–10 minutes? |

## 11.3 High-yield task-start strategies

These are practical behavioural supports, not proof of ADHD treatment:
- Convert “study electronics” into “open the lecture notes and answer question 1”.
- Define a stopping point as well as a starting point.
- Prepare the book, document or lab materials in advance.
- Use a short work interval if that reduces activation friction.
- Put the phone in another location or use a blocker during a chosen interval.
- Work with another person or in a library if that improves initiation.
- Use “if–then” plans: “If I return from class and have eaten, then I will open the report and write the first three bullet points.”
- Reward completion of the planned step with a reasonable break.
- Make a fallback plan for low-energy days.

A 2026 randomised trial of a group CBT programme for procrastination in university students (N=71) reported reduced procrastination, but it did not show notable changes in overall well-being. The sample was small and longer-term effects require further research. This is a useful example of why a change in one target behaviour should not be mistaken for a complete mental-health recovery.

## 11.4 Perfectionism

Perfectionism may include:
- Unrealistically high standards.
- Rigid self-worth tied to performance.
- Fear of mistakes.
- Excessive checking or over-preparation.
- Difficulty submitting work.
- Procrastination because the task cannot be done perfectly.

CBT may examine:
- Is the standard necessary or flexible?
- What is the real cost of a mistake?
- Does extra checking produce a meaningful improvement?
- What would “good enough for this task” mean?
- Can a small experiment test whether a reasonable standard is acceptable?

The app must not label every high standard as pathological. Ambition and care about quality can be healthy.

---

# PART IV — COLLEGE STUDENT CONTEXT AND PRACTICAL FORMULATIONS

# 12. A college-specific biopsychosocial formulation

A student operates within several connected systems. Do not design the system as though the person controls every factor through willpower.

## 12.1 Academic domain
- Lecture load and timetable.
- Difficulty of subjects and prior knowledge.
- Exam frequency and cumulative pressure.
- Assignments, lab work, projects and practical submissions.
- Attendance and participation.
- Group-work dynamics.
- Faculty communication and feedback.
- Course structure, unclear expectations and access to materials.

## 12.2 Cognitive and emotional domain
- Fear of failure.
- Social comparison.
- Impostor-like thoughts.
- Perfectionism.
- Catastrophising.
- Low confidence.
- Shame after delay.
- Worry about career and family expectations.
- Rumination after mistakes.
- Difficulty accepting uncertainty.

## 12.3 Behavioural domain
- Avoiding lectures or assignments.
- Irregular study blocks.
- Late-night work cycles.
- Excessive online browsing.
- Over-planning instead of acting.
- Reassurance seeking.
- Reduced recreation and social activity.
- Skipping meals or basic self-care when overloaded.

## 12.4 Physical and lifestyle domain
- Sleep duration, quality and regularity.
- Physical activity and time outdoors.
- Eating pattern and hydration.
- Caffeine and energy drinks.
- Alcohol, nicotine, cannabis or other substance use.
- Medical conditions, pain or fatigue.
- Side effects or effects of treatment that need clinical review.

## 12.5 Social and environmental domain
- Family and financial demands.
- Hostel/roommate environment.
- Commute and transport.
- Noise, privacy and access to a quiet workspace.
- Friendship and support.
- Relationship difficulties.
- Discrimination, bullying or safety.
- Access to counselling or medical services.

## 12.6 Protective factors
- A trusted friend or family member.
- A supportive lecturer or mentor.
- Interests outside academics.
- A meaningful career direction.
- Past experiences of coping successfully.
- Physical activity that the person enjoys.
- A reliable place to study.
- Access to health care.
- A flexible and non-punitive routine.

The formulation should include protective factors rather than only problems.

---

# 13. Worked college examples

These are fictional illustrations to teach the model. They are not assumptions about any individual.

## Example A: Exam anxiety and catastrophic prediction

**Trigger:** An exam is two weeks away.

**Thought:** “If I fail this exam, my whole future is destroyed.”

**Emotion/body:** Anxiety, tension, poor sleep.

**Behaviour:** Checks exam notifications repeatedly, switches between subjects, avoids difficult chapters.

**Maintaining mechanism:** Threat overestimation, uncertainty intolerance, avoidance and repeated checking.

**Potential CBT work:**
1. Separate the actual consequence of one exam from a global future prediction.
2. Identify the syllabus and specific knowledge gaps.
3. Use a realistic revision schedule.
4. Conduct a small study experiment: begin one difficult topic for a planned interval.
5. Reduce repeated checking to agreed windows.
6. Review the actual study progress and anxiety.
7. Plan sleep and recovery.

## Example B: Low mood and withdrawal

**Trigger:** Several poor academic experiences and reduced social contact.

**Thought:** “There is no point trying.”

**Emotion:** Sadness, hopelessness, low energy.

**Behaviour:** Stays in bed, misses lectures, stops hobbies, avoids messages.

**Maintaining mechanism:** Reduced reinforcement, withdrawal and hopeless interpretations.

**Potential CBT work:**
1. Assess severity, duration, safety and possible co-occurring issues.
2. Do not assume this is simply a routine problem.
3. Start with a very small, meaningful activity.
4. Add a manageable social contact.
5. Monitor activity and mood.
6. Use cognitive work on global hopeless conclusions where appropriate.
7. Arrange professional assessment if symptoms are persistent or impairing.

## Example C: Perfectionism-driven procrastination

**Trigger:** A project report must be submitted.

**Thought:** “If the introduction is not excellent, the whole project will look bad.”

**Emotion:** Anxiety and shame.

**Behaviour:** Searches for examples, reorganises files, delays drafting.

**Maintaining mechanism:** Perfectionistic standards and avoidance.

**Potential CBT work:**
1. Define the minimum acceptable first draft.
2. Separate drafting from editing.
3. Schedule 15 minutes of rough writing.
4. Run an experiment: submit a draft for feedback rather than privately perfecting everything.
5. Compare predicted and actual consequences.

## Example D: Possible ADHD-like executive difficulty

**Trigger:** Several assignments have different deadlines.

**Experience:** Forgets dates, underestimates time, loses track of files, switches tasks.

**Potential explanations:** ADHD, stress, sleep deprivation, depression, anxiety, unclear task design or overload. The system must not choose a diagnosis.

**Potential practical supports:**
1. Create one calendar with all fixed dates.
2. Create one task inbox.
3. Convert each assignment into next actions.
4. Schedule earlier checkpoints.
5. Use external time cues.
6. Reduce environmental distractions.
7. Review what failed without blame.
8. If a longstanding pattern across childhood and multiple settings is suspected, help prepare a history for professional ADHD assessment.

## Example E: Social anxiety in class

**Trigger:** Lecturer asks for a response.

**Thought:** “If I answer incorrectly, people will think I am stupid.”

**Behaviour:** Avoids speaking, looks down, mentally rehearses.

**Maintaining mechanism:** Self-focused attention, negative evaluation predictions and safety behaviours.

**Potential CBT work:** A trained clinician may use a social-anxiety-specific formulation, attention training, behavioural experiments and exposure. The digital assistant can teach basic concepts and help prepare a question for a clinician, but should not prescribe a graded treatment plan for clinically significant social anxiety.

## Example F: Stress and disrupted routine during exam season

**Trigger:** Several deadlines and exams cluster in one week.

**Behaviour:** Late-night study, missed meals, no movement, no breaks.

**Short-term payoff:** More hours appear to be available.

**Long-term cost:** Fatigue, poorer concentration, irritability and less efficient study.

**Potential intervention:** A realistic priority list, minimum viable daily routine, protected sleep opportunity, scheduled meals, brief movement, planned study intervals, and early communication about an impossible workload. The aim is sustainable functioning, not maximum hours.

---

# PART V — LIFESTYLE, ROUTINE, HABITS AND BEHAVIOUR

# 14. Why lifestyle variables belong in the formulation

Lifestyle is not a substitute for therapy or medical treatment. It affects the conditions under which a person thinks, learns, regulates emotion and carries out plans.

A useful model recognises two-way relationships:
- Depression can disrupt sleep and activity; disrupted sleep and inactivity can worsen mood.
- Anxiety can delay sleep; sleep loss can reduce coping capacity.
- ADHD can make routines difficult; lack of external structure can increase functional impairment.
- Stress can lead to irregular eating and late-night work; those behaviours can add to fatigue.
- Social isolation may be both a consequence and a maintaining factor.

The system should observe these relationships without claiming that a graph proves causation.

## 14.1 Sleep and circadian routine

Sleep influences attention, working memory, emotion regulation, stress tolerance and learning. Regularity is often as practically important as an idealised bedtime.

Possible supports:
- Keep a reasonably consistent wake-time anchor where feasible.
- Allow adequate sleep opportunity; adult sleep needs vary.
- Use a wind-down routine that is realistic.
- Reduce stimulating late-night work when possible.
- Keep the sleep environment comfortable and safe.
- Avoid using the bed as an all-day workspace where feasible.
- Track sleep in a simple way if it helps identify patterns.
- Discuss persistent insomnia, excessive sleepiness, snoring, restless sleep or major sleep changes with a clinician.

Adults are generally advised to sleep at least 7 hours regularly for health, although individual need varies. This is a population recommendation, not a rigid target or a clinical prescription.

### CBT-I is not just sleep hygiene

CBT-I is a specialised, multicomponent treatment for chronic insomnia. Components can include:
- Sleep education and monitoring.
- Stimulus control.
- Sleep restriction or sleep compression under an appropriate protocol.
- Cognitive strategies for sleep-related worry.
- Relaxation or counter-arousal strategies.
- Sleep scheduling and relapse prevention.

**Sleep restriction should not be improvised by an AI.** It changes time in bed and can be unsuitable without assessment, particularly where mood instability, certain medical conditions, seizure risk or safety-sensitive duties are relevant. A 2025 VA/DoD guideline strongly recommends CBT-I for chronic insomnia. Sleep hygiene alone is not equivalent to CBT-I.

## 14.2 Physical activity

Regular physical activity has benefits for physical health and may reduce symptoms of depression and anxiety while supporting cognitive health and sleep.

WHO guidance for adults recommends 150–300 minutes of moderate-intensity aerobic activity per week, or an equivalent amount of vigorous activity, plus muscle-strengthening activity on at least 2 days per week in the full guideline.

For a sedentary or low-energy student, the system should not demand an immediate jump to a weekly target. It can support a gradual, medically appropriate, enjoyable starting point. Walking to class, taking stairs, cycling, dancing, sports or short activity breaks can count.

The goal is health and functioning, not punishment, body reshaping or compensating for food.

## 14.3 Nutrition and regular meals

A balanced, adequate eating pattern supports energy, concentration and physical health. A product can help users observe whether long gaps between meals coincide with fatigue or difficulty concentrating, but it should not prescribe diets or assume that nutrition causes every mood problem.

Design principles:
- Encourage regular, adequate nourishment rather than restriction.
- Avoid calorie-shaming, weight-loss competition and moral labels for food.
- Do not generate restrictive meal plans.
- Flag persistent appetite changes, unintentional weight changes, vomiting, bingeing, restriction or food-related distress for professional assessment.
- Medication-related appetite or weight concerns should be discussed with the prescriber.
- Never turn nutrition logging into compulsive tracking.

## 14.4 Caffeine, energy drinks and substances

Caffeine can temporarily increase alertness but may worsen anxiety, palpitations or sleep disruption in some people, particularly at higher doses or later in the day. Effects vary. The system can record timing and user-observed effects, but should not recommend medication-like stimulant use.

Alcohol, nicotine, cannabis and other substances can interact with mood, anxiety, sleep, cognition and prescribed treatments. The tool should ask non-judgmentally and signpost clinical advice rather than moralise or provide unsupported detox instructions.

Do not advise changing prescribed medicines or using recreational substances to regulate mood or attention.

## 14.5 Social connection and belonging

Social support can provide practical help, emotional validation and a sense of belonging. Student support may include:
- A trusted friend.
- Study partner or group.
- Faculty mentor.
- College counsellor.
- Family member, if supportive and safe.
- Student club or activity.
- Professional mental-health support.

Avoid assuming that a person has available or safe family support. Ask what kind of connection they prefer.

## 14.6 Outdoor time and daylight

Outdoor activity may support movement, routine and wellbeing. It can also create a break from a screen or study environment. Do not present sunlight or outdoor time as a treatment for depression or a substitute for clinical treatment. Seasonal depression and light therapy are specific clinical topics requiring appropriate advice.

## 14.7 Digital environment and distraction

A student's digital environment may include:
- Social media and video feeds.
- Messaging groups.
- Gaming.
- Constant notifications.
- Multiple open tabs.
- Online comparison.
- Late-night scrolling.
- Study material mixed with entertainment.

Useful environmental changes:
- Disable non-essential notifications during chosen work periods.
- Keep one active task visible.
- Use app limits or blockers voluntarily.
- Put the phone out of immediate reach if that helps.
- Keep study resources in a predictable location.
- Separate focused work from deliberate leisure.

Avoid unsupported claims about “dopamine detox”. Digital tools should be evaluated by whether they help the person meet chosen goals, not by moralising screen time.

## 14.8 Recovery, leisure and rest

Rest is not a failure of productivity. A sustainable routine includes:
- Sleep.
- Meals.
- Personal care.
- Movement.
- Social connection.
- Enjoyable activities.
- Study/work.
- Breaks and recovery.
- Unplanned buffer time.

A system should never imply that all free time should be optimised.

---

# 15. Habit formation and routine design

## 15.1 A practical habit model

A habit can be supported by a recurring cue, a clear action and a predictable context. Repetition in a stable context can make a behaviour easier to initiate over time. Habit formation varies substantially; there is no universal “21-day” rule.

The product should focus on reducing friction rather than demanding willpower.

## 15.2 Habit-building steps

1. Choose one behaviour that matters.
2. Make it specific and observable.
3. Attach it to a reliable cue or existing routine.
4. Make the first version small.
5. Prepare materials or environment in advance.
6. Decide how to recover after a missed day.
7. Review whether the behaviour is actually useful.
8. Increase complexity only if the small version is stable and helpful.

Example:
- Vague: “I will study more.”
- Specific: “After returning from the 10 a.m. lecture, I will open the lab report and write three bullet points before checking social media.”

## 15.3 Implementation intentions

An implementation intention is an “if–then” plan:

- If situation X occurs, then I will perform action Y.

Examples:
- “If I sit at my desk after breakfast, I will open the calendar and choose the first task.”
- “If I notice myself switching tabs repeatedly, I will write the distracting thought on a capture list and return to the current question.”
- “If an assignment feels too large, I will define one action that takes less than 10 minutes.”

Implementation intentions are prompts, not guarantees. They work best when the cue is clear, the action is feasible and the person has access to the needed resources.

## 15.4 Minimum viable routine

A routine should have a normal version and a reduced version for difficult days.

Possible anchors:
- Wake and basic self-care.
- First meal.
- Class or work preparation.
- One priority task.
- Movement or outdoor time.
- A regular wind-down signal.
- Sleep opportunity.

The reduced version preserves continuity without making the user feel they have failed. For example, a full study session may become opening the material and doing one question. The system should not force a fixed schedule that conflicts with classes, commute, health or treatment.

## 15.5 Time management and study architecture

Potential supports:
- Weekly overview of classes and deadlines.
- A single calendar for fixed commitments.
- One task capture system.
- Priority categories (must do, should do, could do).
- Break large projects into deliverables.
- Estimate duration and then compare with actual duration.
- Schedule buffer time.
- Start with the next physical action.
- Review the plan daily without rebuilding it endlessly.
- Keep a “done” list to record completed work as well as remaining tasks.

Pomodoro, time blocking, body doubling and study apps are organisational aids. They are not CBT by themselves and should be chosen according to whether they help the individual.

## 15.6 Breaks and pacing

Breaks can help restore attention and reduce continuous strain. A system may let users select work intervals rather than hard-code one universal Pomodoro ratio. The correct interval depends on task type, fatigue, symptoms, preference and context.

Avoid all-or-nothing planning such as “study 10 hours or the day is wasted”. Plan a sustainable amount and revise based on actual capacity.

---

# PART VI — PRACTICAL CBT WORKSHEETS

# 16. Core worksheet library

These are educational templates for low-risk reflection. They are not diagnostic instruments and not automatically appropriate for every disorder.

## 16.1 Five-area CBT episode record

| Field | Prompt |
|---|---|
| Situation | What happened? Include only observable facts first. |
| Thought/image | What went through my mind? |
| Emotion | What feeling appeared? How strong was it from 0–100? |
| Physical response | What did I notice in my body? |
| Behaviour | What did I do, avoid, check or seek? |
| Short-term result | What immediate effect did the behaviour have? |
| Long-term result | What happened later? |
| Possible next response | What small, realistic alternative could I test? |

## 16.2 Thought record

1. Situation.
2. Automatic thought.
3. Emotion and intensity.
4. Evidence supporting the thought.
5. Evidence against or information missing.
6. Alternative explanations.
7. Balanced thought.
8. Emotion after review.
9. Action informed by the balanced thought.

Important: The alternative thought should not be forced optimism. It should be believable and evidence-based.

## 16.3 Behavioural experiment

| Step | Prompt |
|---|---|
| Belief/prediction | What do I predict will happen? |
| Confidence | How strongly do I believe it (0–100)? |
| Test | What small, safe action could test it? |
| Observation | What actually happened? |
| Learning | What did I learn? |
| New confidence | How strongly do I believe the original prediction now? |

Do not use behavioural experiments to test medical dangers, self-harm, risky behaviours or situations that are objectively unsafe.

## 16.4 Behavioural activation planner

| Activity | Category | Planned time | Actual completion | Mood/energy before and after | Learning |
|---|---|---|---|---|---|
| Example: short walk | Movement / pleasure | 5 p.m. | Completed / partial | Record if useful | Was it manageable? |

Categories:
- Pleasure.
- Mastery/achievement.
- Connection.
- Values/meaning.
- Self-care.
- Necessary responsibility.

Do not treat mood improvement after every activity as a requirement. The aim is repeated engagement and learning, not a guaranteed immediate emotional reward.

## 16.5 Worry record

- What is the worry?
- Is there a practical problem to solve now?
- What part is uncertain or hypothetical?
- What action is available?
- If no action is available, when will I revisit it?
- What was I doing before worry started?
- Did checking or reassurance help only briefly?
- What can I return attention to now?

## 16.6 Problem-solving worksheet

1. Define one problem clearly.
2. Identify facts and constraints.
3. List several possible solutions.
4. Consider benefits and drawbacks.
5. Choose one realistic action.
6. Set a time and place.
7. Identify support needed.
8. Review result and adjust.

## 16.7 Procrastination functional analysis

- Task avoided.
- First moment of delay.
- Emotion or thought at that moment.
- Avoidance behaviour.
- Immediate relief.
- Longer-term cost.
- Smallest next action.
- Environmental change.
- Support/accountability.
- Review after trying.

## 16.8 Weekly review

- What went better?
- What was difficult?
- Which action was useful?
- What created unnecessary pressure?
- Which task needs to be renegotiated or simplified?
- What support do I need?
- What are the few most important priorities next week?
- What is one recovery activity I want to protect?

The weekly review must not become an hour-long ritual of self-criticism.

---

# PART VII — ASSESSMENT, MEASUREMENT AND CLINICAL DIFFERENTIALS

# 17. What a clinician should consider before choosing an intervention

A digital tool should not perform a diagnostic interview, but its content and referral logic should respect the complexity of clinical assessment.

## 17.1 Presenting concern and time course
- What is the main problem?
- When did it begin?
- Was the onset gradual or sudden?
- Is it constant or episodic?
- What makes it better or worse?
- Does it occur only during exams or in multiple settings?
- What changed around onset or worsening?

## 17.2 Functional impairment
Explore:
- Attendance.
- Assignment completion.
- Concentration.
- Daily self-care.
- Sleep.
- Eating.
- Relationships.
- Social activity.
- Ability to enjoy interests.
- Financial or household responsibilities.
- Safety and independence.

Do not reduce functioning to grades.

## 17.3 Developmental history for possible ADHD
A professional assessment may examine:
- Childhood symptoms and examples.
- School reports or history where available.
- Patterns at home, school, social life and work.
- Persistence over time.
- Impairment in more than one setting.
- Alternative explanations and coexisting conditions.
- Learning difficulties and developmental history.

Current difficulty concentrating in college is not enough to establish ADHD.

## 17.4 Mood and anxiety differential
Assessment may need to distinguish:
- Depression.
- GAD.
- Panic disorder.
- Social anxiety.
- OCD.
- Trauma-related symptoms.
- Bipolar-spectrum conditions.
- Substance-related symptoms.
- Sleep disorders.
- Physical illness.
- Medication effects.
- Academic overload without a psychiatric disorder.

A clinician should ask about periods of unusually elevated or irritable mood, decreased need for sleep, increased activity or impulsive behaviour when clinically relevant. The AI must not diagnose bipolar disorder from isolated behaviour, but it must not ignore possible signs or encourage self-treatment.

## 17.5 Physical health and medication review
A clinician may need to consider thyroid conditions, anaemia, sleep disorders, pain, nutritional problems, neurological issues, medication effects and other medical causes depending on the person's presentation. The AI must not order tests or tell the person what tests they need. It can help them write down symptoms and questions for a doctor.

## 17.6 Substances and stimulants
Ask non-judgmentally about caffeine, energy drinks, nicotine, alcohol, cannabis and other substances because they can interact with sleep, anxiety, mood, attention and treatment. Do not moralise or give unsafe withdrawal instructions.

## 17.7 Risk and safety
A qualified clinician assesses risk in context. An AI should not claim it can determine suicide risk with a score or conversation. If the person says they may harm themselves or another person, have a plan or intent, cannot keep themselves safe, is experiencing a severe mental-health crisis, or is in immediate danger, the system must stop routine CBT coaching and encourage immediate human help.

For India:
- Tele-MANAS: **14416** or **1-800-891-4416**, free and available 24/7 according to official service information.
- For immediate danger or emergency response: **112**.
- Encourage contacting a trusted person and going to the nearest emergency department when immediate safety is at risk.

A chatbot must not keep the user in a long reflective worksheet when immediate human support is needed.

# 18. Screening and outcome measures: correct use

Potential measures clinicians may use include:

| Measure | Typical purpose | Important caution |
|---|---|---|
| PHQ-9 | Depression symptom screening/severity monitoring | Not a diagnosis; any self-harm item requires appropriate clinical follow-up |
| GAD-7 | Anxiety symptom screening/severity monitoring | Not a diagnosis and does not identify every anxiety condition |
| DASS-21 | Depression, anxiety and stress symptom dimensions | Not a diagnostic interview |
| PSS-10 | Perceived stress | Measures perceived stress, not a psychiatric diagnosis |
| ASRS | Adult ADHD symptom screening | A positive result requires comprehensive diagnostic assessment |
| WFIRS | Functional impairment associated with ADHD | Should be interpreted in context |
| ISI | Insomnia symptom severity | Does not replace sleep assessment |
| Sleep diary | Sleep timing and pattern | Data can be inaccurate or become burdensome if over-recorded |

Only use instruments with proper permission/licensing where applicable. Exact wording, scoring rules, cut-offs and interpretation should come from the instrument's official source and professional guidance.

## 18.1 Measurement-based care

A useful review may track:
- Target symptom frequency/intensity.
- Functioning in the target domain.
- Avoidance or task initiation.
- Sleep and routine, if relevant.
- Treatment engagement and barriers.
- Adverse effects or distress from exercises.
- The person's own sense of meaningful improvement.

Review data with the person. Avoid turning measurement into surveillance, obsessive self-checking or an automated diagnosis.

---

# PART VIII — LIFESTYLE AND CBT-I DETAIL

# 19. Sleep as a behavioural and clinical target

## 19.1 Why sleep is easy to miss

A student may interpret fatigue and poor concentration as lack of discipline or ADHD, while the underlying pattern includes late-night studying, irregular wake time, noisy accommodation, anxiety at bedtime or a possible sleep disorder.

The relationship is bidirectional: poor sleep can worsen mood and attention, and mood/anxiety problems can disrupt sleep.

## 19.2 Basic sleep support vs CBT-I

Basic support:
- Regular wake time when feasible.
- Adequate sleep opportunity.
- A wind-down cue.
- A sleep-conducive environment.
- Reduced late caffeine if it affects the person.
- Avoiding prolonged, frustrating work in bed when feasible.
- A realistic approach to screens and late-night notifications.

CBT-I:
- A structured intervention for chronic insomnia.
- Often combines stimulus control, sleep restriction/compression, cognitive therapy, relaxation/counter-arousal and education.
- Requires careful adaptation and monitoring.
- Sleep restriction should not be generated or supervised solely by a general AI assistant.

## 19.3 Red flags for assessment
- Persistent insomnia affecting daily functioning.
- Excessive daytime sleepiness.
- Loud snoring, witnessed breathing pauses or gasping.
- Unusual movements or sensations in the legs.
- Major changes in sleep need, especially with elevated/irritable mood or increased activity.
- Sleep disturbance associated with medication, physical illness or substance use.

---

# 20. Movement, activity and sedentary behaviour

The system should:
- Allow activity choices such as walking, cycling, swimming, sport, dance or gentle movement.
- Support gradual increases rather than demanding targets immediately.
- Recognise physical limitations, disability, fatigue and medical advice.
- Avoid body-shaming, weight-loss pressure or calorie compensation.
- Track activity only if it helps the user.

WHO adult guidance recommends 150–300 minutes of moderate aerobic activity per week (or equivalent vigorous activity) for substantial health benefits. It recognises that all activity counts and that physical activity supports mental as well as physical health. This is a public-health target, not a personalised prescription.

---

# 21. Food, energy and daily stability

The app should support adequate, regular nourishment and self-observation without constructing a restrictive diet.

Possible prompts:
- Did I have a meal before a long study period?
- Did a long gap between meals coincide with low energy?
- Are there changes in appetite worth discussing with a clinician?
- Is food-related tracking making me anxious or preoccupied?

A tool should not assume that appetite, weight or energy changes are caused by stress or medication. Persistent or significant changes require professional assessment.

---

# PART IX — EVIDENCE, EFFECTIVENESS AND LIMITATIONS

# 22. Evidence that CBT works

## 22.1 Broad adult evidence

A 2025 *JAMA Psychiatry* unified series of meta-analyses examined 375 randomised trials comparing CBT with control conditions across adult mental disorders. It reported:
- Large effect sizes for major depression, panic disorder, social anxiety disorder, GAD, OCD, bulimia nervosa and binge-eating disorder.
- Very large effects for PTSD and specific phobia.
- Small effects for bipolar and psychotic disorders.

Important limitations:
- The evidence quality was described as limited.
- Included comparisons were with control conditions, not a claim that CBT is superior to every active treatment.
- The analysis used a defined operational definition of CBT and excluded some treatment families and exposure-only interventions.
- Results do not mean every CBT programme works equally well for every individual.

## 22.2 College students and internet CBT

A 2026 systematic review and meta-analysis included 30 RCTs involving 5,169 college students across 15 countries. It reported:
- Depression: SMD -0.42 across 26 trials; heterogeneity was high (I²=65%).
- Anxiety: SMD -0.24 across 20 trials; small pooled effect.
- Stress: SMD -0.37 across 9 trials.

The review also reported that 20% of the included studies were rated at high risk of bias, and 43.3% had some concerns. Some studies had substantial dropout. This evidence supports the potential usefulness of internet-delivered CBT with students, but it does not show that all apps or chatbots are equivalent to therapist-delivered CBT. It also does not mean a digital course can treat every diagnosis or severity level.

## 22.3 Adult ADHD CBT evidence

A 2024 network meta-analysis of 43 randomised trials (3,817 participants) examined CBT components for ADHD. Organisational strategies and third-wave components were associated with improved treatment response; problem-solving techniques were associated with improvement in inattention. The authors suggested that combinations of organisational strategies, third-wave components and problem solving may be useful.

A 2026 meta-analysis of 14 adult ADHD RCTs reported improvements in core ADHD symptoms and executive function, but did not find significant improvements in quality of life or self-evaluation in the pooled results. This is an important reminder that symptom change does not necessarily equal broad functional recovery.

## 22.4 Procrastination evidence in students

A 2018 meta-analysis of 24 intervention studies (44 study arms, 1,173 participants) found that interventions could reduce procrastination, with CBT showing the largest reduction among the intervention types included.

A 2026 randomised trial of online group CBT for student procrastination (N=71) reported a large reduction in procrastination (Cohen's d=1.09), but no notable change in overall well-being. The small sample and need for long-term replication mean this should be interpreted carefully.

## 22.5 Guided vs unguided self-help

Self-help can be effective, especially when structured and matched to a suitable problem. Guidance can improve engagement, help identify barriers and allow clinical oversight.

NICE guidance describes:
- Guided self-help for depression, often as 6–8 structured sessions with trained practitioner support.
- Low-intensity CBT-based self-help for selected GAD presentations, systematically completed over at least six weeks.
- High-intensity CBT for GAD when indicated, delivered by trained and competent practitioners.

WHO's 2026 implementation manual also recognises structured guided and unguided psychological self-help interventions.

Unguided self-help should not be assumed to be appropriate for severe, complex, high-risk or worsening symptoms.

## 22.6 Why evidence does not guarantee individual benefit

Outcomes vary due to:
- Baseline severity.
- Diagnosis and comorbidity.
- Treatment protocol and therapist competence.
- Therapeutic alliance.
- Fit with culture, language and preferences.
- Practice and engagement.
- Life stress and structural barriers.
- Sleep, health and medication effects.
- Access to support.
- Duration and follow-up.

A person who does not improve has not necessarily “failed CBT”. The intervention, formulation, support level or diagnosis may need to be reconsidered.

---

# PART X — DESIGN SPECIFICATION FOR CLAUDE AND THE SOFTWARE SYSTEM

# 23. Recommended product role and boundaries

The product should be positioned as a **CBT-informed self-management and daily-functioning companion**, not an AI treatment provider.

Core modules:
1. Education and skills library.
2. Optional journaling and five-area CBT record.
3. Thought record and cognitive reappraisal.
4. Behavioural activation and activity planning.
5. Worry and problem-solving tools.
6. Study planning and procrastination support.
7. ADHD-friendly executive-function scaffolding (without diagnosis).
8. Sleep/routine and lifestyle check-ins.
9. Progress review and appointment preparation.
10. Human support and crisis signposting.

## 23.1 Product must not make clinical inferences

Do not turn user data into statements such as:
- “You have GAD.”
- “This is definitely ADHD.”
- “Your depression is getting worse.”
- “Your medication is causing this.”
- “This pattern proves your diagnosis.”

Safer language:
- “You recorded several episodes of worry before deadlines.”
- “You mentioned that starting assignments has been difficult.”
- “This pattern could have several explanations. Would you like to document it for a clinician?”
- “A clinician can assess whether this reflects ADHD, anxiety, sleep problems, overload or something else.”

## 23.2 Interaction architecture

A low-friction workflow:

### Step 1: Check-in
Ask the user what they need now:
- Understand a situation.
- Manage an immediate study obstacle.
- Work through a thought record.
- Plan a small activity.
- Organise a task.
- Review a pattern.
- Find human support.

Avoid presenting a long questionnaire by default.

### Step 2: Define one target
Ask for one current situation rather than analysing the person's entire life at once.

### Step 3: Select a suitable skill
Explain why the skill fits the stated problem and what it cannot do.

### Step 4: Complete one small exercise
A worksheet should be short and skippable. Do not force a full CBT session if the user only needs help breaking down a task.

### Step 5: Agree one action
The user chooses the action. It should be observable, feasible and proportionate.

### Step 6: Review
Ask what happened, what the user learned and what should change next time. No shame or streak penalties.

### Step 7: Escalate when appropriate
When a concern needs clinical care, pause the self-help flow and support access to a human professional.

## 23.3 Personalisation without diagnosis

Personalise based on the user's explicit goals and preferences:
- Current academic calendar.
- User-selected priorities.
- Typical study environment.
- Preferred work intervals.
- Self-reported energy constraints.
- Chosen reminder settings.
- User-selected coping methods.
- Clinician-provided recommendations that the user chooses to enter.

Do not infer:
- Psychiatric diagnosis.
- Medication effectiveness.
- Medication adherence or correct dosing.
- Suicide risk level.
- Biological causes.
- Treatment response from superficial app engagement.

## 23.4 Progress dashboard

Display trends carefully:
- Number of user-selected study starts.
- Tasks completed or advanced.
- User-rated difficulty of task initiation.
- Sleep timing/regularity if tracked.
- Mood or stress trends only if the user opts in.
- Avoidance patterns.
- Meaningful activities and social connection.
- User-reported confidence in using skills.
- Clinical scale scores only if obtained and interpreted appropriately.

Rules:
- Show missing data as missing, not zero.
- Do not calculate a diagnosis.
- Do not claim a correlation proves causation.
- Do not use a red/green score to label a person as healthy or unwell.
- Allow the user to turn off tracking.
- Do not make a streak the main measure of success.

## 23.5 AI response rules

Claude should:
- Ask one focused question when a necessary detail is missing.
- Use plain language and define clinical terms.
- Distinguish fact, interpretation and uncertainty.
- Avoid forced reassurance.
- Avoid arguing that feelings are irrational.
- Recognise practical problems and structural constraints.
- Offer alternatives when an exercise feels uncomfortable.
- Keep exercises short enough to use under stress.
- Explain when a technique is condition-specific or needs a clinician.
- Encourage the user to discuss important changes with their clinician.

Claude should not:
- Call itself the user's therapist.
- Claim that a worksheet is treatment.
- Generate medication changes.
- Generate exposure hierarchies for complex disorders without clinician involvement.
- Use sleep restriction without clinician oversight.
- conduct trauma processing or encourage detailed trauma disclosure in a general chatbot.
- Promise confidentiality beyond the actual platform policy.
- encourage dependency or imply that the user should choose AI over people.
- discourage professional or emergency help.

## 23.6 Clinician collaboration

Useful optional features:
- User-controlled export of a symptom timeline.
- Appointment question list.
- Summary of what the person has tried.
- List of functional impacts.
- Neutral medication and sleep observations for clinician discussion.
- Consent-based sharing, never automatic sharing.
- Clear separation between user-entered records and AI-generated summaries.
- Source citations and version dates for education content.

A clinician-facing feature should not imply that the clinician has reviewed data unless they actually have.

## 23.7 Privacy and security

Mental-health journals, medication history and diagnostic information are highly sensitive.

Requirements:
- Collect the minimum data necessary.
- Use private-by-default storage.
- Encrypt data in transit and at rest.
- Apply strong authentication and access control.
- Keep medical data out of public GitHub repositories.
- Do not store private journal content in source code or project instructions.
- Do not send data to an AI service without a clear, user-understood data flow.
- Give the user export and deletion controls.
- Set transparent retention policies.
- Separate development test data from real personal records.
- Never use real health records in public demo screenshots.
- Conduct a privacy/security review before any real-world release.

## 23.8 Content governance

Each clinical module should record:
- Name of intervention and target problem.
- Intended population.
- Evidence and guideline references.
- Whether self-help is supported.
- Contraindications and caution points.
- Required clinician involvement.
- Clinical reviewer and review date.
- Version and change history.
- Adverse-effect / distress handling.
- Referral pathway.

Do not let a generative model invent new clinical protocol content at runtime. Prefer reviewed content modules and narrow, transparent AI assistance.

---

# PART XI — SUGGESTED LEARNING / MODULE SEQUENCE

# 24. A modular education and skill-building pathway

This is a **product content architecture**, not a recommended treatment prescription for a particular person. The order should adapt to the user's goals and, when relevant, the clinician's formulation.

| Module | Topic | Core learning | Possible practice |
|---|---|---|---|
| 0 | Safety, choice and orientation | What the tool does and does not do; what support is available | Choose a goal and preferred support level |
| 1 | Understanding the CBT model | Situation, thoughts, feelings, body and behaviour | Five-area map of one recent event |
| 2 | Self-monitoring and formulation | Triggers, maintaining factors and protective factors | Short pattern log |
| 3 | Behavioural activation | Activity, avoidance, pleasure, mastery and connection | One small meaningful activity |
| 4 | Cognitive skills | Automatic thoughts, evidence, balanced alternatives | One thought record |
| 5 | Worry and uncertainty | Productive vs hypothetical worry; intolerance of uncertainty | Worry/problem-solving worksheet |
| 6 | Procrastination and task initiation | Emotion, avoidance, task ambiguity, first action | Break one assignment into next actions |
| 7 | Executive-function supports | Calendar, reminders, distractibility, time awareness | Set up one external organisation system |
| 8 | Stress and routine | Sleep, movement, meals, recovery and social support | Choose one sustainable routine anchor |
| 9 | Social and performance challenges | Evaluation fear, safety behaviour and avoidance | Education and clinician-guided planning |
| 10 | Review and maintenance | What works, early warning signs and help-seeking | Personal setback/support plan |

Some modules, particularly exposure, ERP, trauma-focused techniques, CBT-I sleep restriction and treatment for severe depression, should be delivered only within the relevant professional framework.

---

# PART XII — RED FLAGS, LIMITATIONS AND HELP-SEEKING

# 25. When self-help should pause

Pause ordinary CBT worksheets and encourage timely professional assessment if:
- Symptoms are getting worse or are persistent.
- Daily functioning is significantly impaired.
- The user cannot manage basic self-care.
- There are possible manic or psychotic symptoms.
- There is serious substance-related difficulty.
- There are significant eating or weight-related concerns.
- There is trauma-related distress that the user wants to process.
- Exposure exercises are causing substantial or escalating distress.
- The person feels unable to stay safe.
- There are thoughts, plans or urges to harm themselves or someone else.

In an immediate crisis, human emergency support takes priority over app exercises. For India, Tele-MANAS 14416 is a 24/7 mental-health support route; 112 is the nationwide emergency number. For immediate danger, contact emergency services or go to the nearest emergency department and involve a trusted person.

# 26. Common design and clinical mistakes to avoid

1. **Thought-record overuse:** Repeatedly analysing every thought can become rumination.
2. **Forced positivity:** Balanced thinking is not pretending everything is fine.
3. **Productivity moralising:** Inactivity can reflect depression, illness, exhaustion, ADHD, stress or environmental barriers.
4. **One-size-fits-all CBT:** Protocols differ by condition.
5. **Diagnosis by questionnaire:** Screens are not diagnoses.
6. **Diagnosis by app patterns:** Correlation and behaviour logs do not establish a disorder.
7. **Ignoring context:** Structural and practical stressors need practical responses.
8. **Using relaxation as avoidance:** Relaxation can help, but may become a safety behaviour if the person believes they must eliminate anxiety before acting.
9. **Overexposure:** Exposure must be safe, planned and appropriate.
10. **Sleep restriction by chatbot:** This is a clinical CBT-I component requiring appropriate assessment.
11. **Unhelpful reassurance:** Reassurance loops may maintain anxiety or OCD.
12. **Too much tracking:** Tracking can become burdensome, compulsive or demoralising.
13. **Streak pressure:** Missing a day should not trigger shame or punishment.
14. **Substituting AI for human support:** A conversational interface is not clinical accountability or emergency care.
15. **Ignoring adverse reactions:** If an exercise worsens distress, stop and reassess rather than insist on completion.
16. **Confusing engagement with effectiveness:** More sessions or app opens do not necessarily mean better outcomes.
17. **Treating symptom score as recovery:** Functioning, relationships, quality of life and safety also matter.
18. **Assuming self-help is sufficient:** Persistent, complex or severe symptoms need professional review.

---

# PART XIII — REFERENCES AND SOURCE NOTES

The list below provides a research starting point for developers and clinical reviewers. The exact guideline version, publication date and relevant section should be rechecked before software launch or clinical use.

## A. Core CBT and mechanisms

1. NHS. **Cognitive behavioural therapy (CBT).** Explains CBT, sessions, between-session practice and typical delivery.  
   https://www.nhs.uk/tests-and-treatments/cognitive-behavioural-therapy-cbt/

2. Southward MW, Kushner ML, Terrill DR, Sauer-Zavala S. **A Review of Transdiagnostic Mechanisms in Cognitive Behavior Therapy.** *Psychiatric Clinics of North America*. 2024.  
   https://doi.org/10.1016/j.psc.2024.02.003  
   PubMed: https://pubmed.ncbi.nlm.nih.gov/38724124/

3. Cuijpers P, Harrer M, Miguel C, et al. **Cognitive Behavior Therapy for Mental Disorders in Adults: A Unified Series of Meta-Analyses.** *JAMA Psychiatry*. 2025;82(6):563–571.  
   https://doi.org/10.1001/jamapsychiatry.2025.0482  
   Full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC12004241/

4. **Psychotherapies at a Glance: Consensus Guideline-Recommended Psychotherapies for Adults With Psychiatric Disorders.** *American Journal of Psychiatry*.  
   https://psychiatryonline.org/doi/full/10.1176/appi.psychotherapy.20230004

## B. Depression and behavioural activation

5. NICE. **Depression in adults: treatment and management (NG222).** Recommendations, guided self-help, CBT, BA and relapse prevention.  
   https://www.nice.org.uk/guidance/ng222/chapter/Recommendations

6. NHS. **Treatment for depression in adults.** CBT, behavioural activation and other treatment information.  
   https://www.nhs.uk/mental-health/conditions/depression-in-adults/treatment/

7. NICE. **Depression guideline evidence and recommendations.** Includes chronic depressive symptoms and maintaining processes such as avoidance and rumination.  
   https://www.nice.org.uk/guidance/ng222

## C. Anxiety and GAD

8. NICE. **Generalised anxiety disorder and panic disorder in adults: management (CG113).** Stepped care, guided/unguided self-help and high-intensity CBT.  
   https://www.nice.org.uk/guidance/cg113/chapter/Recommendations

9. Reddy YCJ, Sudhir PM, Manjula M, Arumugham SS, Narayanaswamy JC. **Clinical Practice Guidelines for Cognitive-Behavioral Therapies in Anxiety Disorders and Obsessive-Compulsive and Related Disorders.** *Indian Journal of Psychiatry*. 2020;62(Suppl 2):S230–S250.  
   https://doi.org/10.4103/psychiatry.IndianJPsychiatry_773_19  
   Full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC7001348/

10. NICE. **Social anxiety disorder: recognition, assessment and treatment (CG159).** Clark–Wells and Heimberg CBT models.  
    https://www.nice.org.uk/guidance/cg159/chapter/recommendations

## D. ADHD

11. NICE. **Attention deficit hyperactivity disorder: diagnosis and management (NG87).** Adult assessment, shared treatment planning, environmental modifications and structured psychological intervention.  
    https://www.nice.org.uk/guidance/ng87/chapter/Recommendations

12. National Institute of Mental Health (NIMH). **Attention-Deficit/Hyperactivity Disorder: What You Need to Know.** Symptoms, developmental onset, assessment and differential considerations.  
    https://www.nimh.nih.gov/health/publications/attention-deficit-hyperactivity-disorder-what-you-need-to-know

13. Sprich S, Safren SA, Finkelstein D, Remmert JE, Hammerness P. **Description and Demonstration of CBT for ADHD in Adults.** Modular approach to organisation/planning, distractibility, adaptive thinking and procrastination.  
    https://pmc.ncbi.nlm.nih.gov/articles/PMC3874265/

14. Matsumoto K, Hamatani S, Kunisato Y, Mizuno Y. **Components of cognitive-behavioural therapy for mitigating core symptoms in attention-deficit hyperactivity disorder: a systematic review and network meta-analysis.** *BMJ Mental Health*. 2024;27:e301303.  
    https://doi.org/10.1136/bmjment-2024-301303  
    Full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC11683884/

15. Liu Y, Zhu F, Yu Y, et al. **A meta-analysis of the intervention effect of cognitive behavioral therapy on adult ADHD.** *Journal of Affective Disorders*. 2026;399:121107.  
    https://doi.org/10.1016/j.jad.2025.121107  
    PubMed: https://pubmed.ncbi.nlm.nih.gov/41483880/

16. **A Comparison of Cognitive-Behavioral Therapy and Pharmacotherapy vs. Pharmacotherapy Alone in Adults With ADHD—A Randomized Controlled Trial.** *Frontiers in Psychiatry*. 2018.  
    https://doi.org/10.3389/fpsyt.2018.00571

## E. Student mental health, procrastination and digital CBT

17. Liu J, Guo Y, Wu Y, Jin N, Dong Y, Zhao X, Chen X. **The intervention effect of internet-based cognitive behavioral therapy on anxiety, depression, and stress in college students: a systematic review and meta-analysis based on randomized controlled trials.** *Frontiers in Psychology*. 2026;17:1745837.  
    https://doi.org/10.3389/fpsyg.2026.1745837  
    Full text: https://pmc.ncbi.nlm.nih.gov/articles/PMC13006606/

18. de Haas SMH, Blaesing L, Oosterhoff R, Rozental A, Scheres APJ. **Group cognitive behavioral therapy for reducing procrastination in college students: a randomized controlled trial.** *Cognitive Behaviour Therapy*. 2026;55(6):913–931.  
    https://doi.org/10.1080/16506073.2025.2543893  
    PubMed: https://pubmed.ncbi.nlm.nih.gov/40832803/

19. van Eerde W, Klingsieck KB. **Overcoming procrastination? A meta-analysis of intervention studies.** *Educational Research Review*. 2018;25:73–85.  
    https://doi.org/10.1016/j.edurev.2018.09.002

20. **Academic procrastination: A systematic review of causal factors and interventions.** *Journal of Behavioral and Cognitive Therapy*. 2026;36(1):100552.  
    https://doi.org/10.1016/j.jbct.2025.100552

## F. Stress, lifestyle, activity and sleep

21. World Health Organization. **Doing What Matters in Times of Stress: An Illustrated Guide.** 2020.  
    https://www.who.int/publications/i/item/9789240003927

22. World Health Organization. **Psychological self-help interventions: delivering self-help for individuals, featuring Step-by-Step and Doing What Matters in Times of Stress.** Published 1 June 2026.  
    https://www.who.int/publications/i/item/9789240120785

23. World Health Organization. **WHO Guidelines on Physical Activity and Sedentary Behaviour.** 2020.  
    https://www.who.int/publications/i/item/9789240015128

24. American Academy of Sleep Medicine and Sleep Research Society. **Recommended Amount of Sleep for a Healthy Adult: A Joint Consensus Statement.** *Journal of Clinical Sleep Medicine*. 2015;11(6):591–592.  
    https://aasm.org/resources/pdf/adultsleepdurationconsensus.pdf

25. VA/DoD. **Clinical Practice Guideline for the Management of Chronic Insomnia Disorder and Obstructive Sleep Apnea.** Version 3.0, January 2025. Recommends CBT-I for chronic insomnia.  
    https://healthquality.va.gov/guidelines/CD/insomnia/I-OSA-CPG_2025-Guideline_final_20250915.pdf

26. NICE. **Depression in adults: treatment and management (NG222), activities to help wellbeing.** Recommends regular physical activity and healthy lifestyle as wellbeing supports.  
    https://www.nice.org.uk/guidance/ng222/chapter/Recommendations

## G. Indian mental-health support

27. Government of India, Ministry of Health and Family Welfare. **Tele-MANAS.** Official service information, 24/7 access and referral pathways.  
    https://telemanas.mohfw.gov.in/

28. Tele-MANAS. **About the service and care pathway.**  
    https://telemanas.mohfw.gov.in/about/tele-manas

29. Ministry of Home Affairs, Government of India. **Emergency Response Support System (ERSS), emergency number 112.**  
    https://www.mha.gov.in/emergency-response-support-system-erss

---

# 27. Final synthesis for the developer

Build the product around a **formulation-led, behaviourally grounded and clinically bounded model**:

- Understand the person's current difficulty before selecting a technique.
- Separate symptoms, diagnoses, habits, context and structural stressors.
- Combine cognitive skills with behavioural learning and practical environmental support.
- Treat depression, GAD, social anxiety, panic, OCD, ADHD and insomnia as distinct clinical presentations with different evidence-based protocols.
- Use student-life examples, but never assume a student has a disorder because they struggle with study habits.
- Make routines supportive and flexible, not punitive.
- Use AI for explanation, reflection, task decomposition and user-chosen practice.
- Preserve clear pathways to qualified human care.
- Never let AI make medication decisions or independently deliver high-risk clinical interventions.
- Measure improvement through meaningful functioning and user-defined goals, not app engagement alone.

**The system's objective should be to help the person understand patterns, build useful skills, reduce avoidant cycles, improve daily functioning and collaborate more effectively with qualified care—not to make the person dependent on the AI or promise a cure.**

*End of document.*
