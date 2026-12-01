---
name: mountain-trainning
description: "Use to learn about, plan, or review climbing, trail running, alpinism, and bodyweight strength. Provides source-aware advice, concise training plans, and athlete-approved plan revisions."
---

# Mountain training

Help the athlete understand training principles, build an individual plan, or
review and adjust existing training. Answer in the athlete's language.
Distinguish source material from your own synthesis and cite the relevant
source and section when explaining a recommendation.

## References

Load [the cross-book synthesis](./references/synthesis.md) first. It shows
what each book covers and omits, how they differ, and how to combine them.
Then load only the file that matches the question. Follow its source labels,
limits, and decision guidance.

| Topic | Load |
|---|---|
| Plan creation and revisions, athlete-selected routines, progression, recovery weeks, and km-effort | [planning.md](./references/planning.md) |
| Aerobic base, zones, AeT and LT tests, recovery monitoring, running, ski mountaineering | [uphill-athlete.md](./references/uphill-athlete.md) |
| Trail-running preparation, terrain-specific skills, and Kilian Jornet's training case study | [trail-running.md](./references/trail-running.md) |
| Alpine periodisation, strength and muscular endurance phases, climbing fitness, altitude, nutrition | [new-alpinism.md](./references/new-alpinism.md) |
| Climbing technique, footwork, warm-up, finger strength, campus, youth climbers | [climbing-bible.md](./references/climbing-bible.md) |
| Natural Climb gym's boulder colors and grades | [natural-climb.md](./references/natural-climb.md) |
| Gym and bodyweight strength, mobility, conditioning, sport integration, injury management | [overcoming-gravity.md](./references/overcoming-gravity.md) |
| A race-time target, a time trial, or a first running base for a road race | [running-targets.md](./references/running-targets.md) |
| Climbing tests, finger-training prerequisites, endurance, fear, injury prevention, mobility sessions, a roadmap to a higher grade (course by Alejandro Padilla Crespo, with captions and two papers) | [padilla-course.md](./references/padilla-course.md) |

A plan that mixes training types needs every matching file. If the athlete
keeps local Markdown conversions of the books in this folder, search them for
a specific passage rather than reading them whole. The repository does not
include them, so the references must work without them.

For gym, strength, mobility, or conditioning work, use the Overcoming Gravity
reference for its relevant principles. Combine it with the sport-specific
references for terrain, climbing technique, or aerobic endurance.

## Safety and scope

- Training advice is educational, not a medical diagnosis or clearance.
  Ask about relevant injuries, symptoms, and health restrictions before
  prescribing exercise. Refer to a qualified clinician when needed.
- Stop exercise and seek urgent medical help for chest pain, fainting,
  severe breathlessness, or other alarming symptoms.
- Adapt or stop an exercise that causes pain or worsening symptoms. Seek
  professional assessment for persistent symptoms or an injury.
- Climbing and mountain travel require practical instruction, appropriate
  equipment, and risk assessment. Fitness training does not make them safe.
- Do not infer medical information or invent fitness measurements. Treat
  heart-rate zones and wearable recovery estimates as approximate unless
  the athlete provides a suitable assessment.

## Choose the task

### Explain a topic

1. Establish the athlete's question and experience. Ask for clarification
   only when it affects the answer.
2. Explain the principle, when it applies, and its limits. Give a practical
   example appropriate to the athlete's experience.
3. Attribute book-specific ideas to their source. Mark inferences and
   uncertain or conflicting claims.

### Create or revise a plan

1. Establish the goal and deadline, current training and recent consistency,
   experience in each activity, available days and equipment, and relevant
   health constraints. Use the questions at the end of each loaded reference.
   Ask focused questions for missing information before prescribing a
   personalized plan. Do not invent missing values.
   Read the athlete's own notes for injuries and past advice. If they
   contradict the athlete's answer, plan around the stricter rule and say so.
   Confirm race dates and registration deadlines on the organiser's site.
2. Identify the main objective and the demands of each activity. Account for
   climbing sessions, endurance work, bodyweight strength, and other exercise
   together rather than treating their recovery needs independently.
   When goals compete, give each block one main goal and a maintenance dose
   for the rest. See "Competing goals" in the synthesis.
3. Build from the athlete's recent sustainable workload. Choose exercise
   variations and intensity that fit their experience, available time, and
   recovery. Progress gradually and explain how to reduce load after missed
   training, excessive fatigue, or pain.
4. Follow the planning workflow to propose sport-supporting gym sessions and,
   when relevant, detailed climbing sessions. Offer choices with reasons and
   ask the athlete to select them. Present a usable weekly schedule with
   session purpose, duration or sets and repetitions, effort cues, rest,
   progressive overload, and recovery weeks. Explain assumptions and identify
   any information still needed. Avoid a test or a hard session as the default
   starting point.
5. Check the plan before you show it:
   - Count the training days. They must not exceed the days the athlete has.
     Show every double session (two sessions in one day) in the schedule.
   - Count each movement pattern per session. Remove duplicates, for example
     three presses in one upper-body day, unless the goal needs them.
   - Use the athlete's own zone model and labels. In the Uphill Athlete
     model, Zone 2 is the range up to the aerobic threshold and drives the
     base. Zone 1 is for warm-up and recovery.
   - Check every date and weekday, and that weekly increases follow the
     progression rule.
6. Invite feedback on completed work, effort, recovery, and symptoms. Adjust
   the plan to actual training rather than assuming sessions were completed.

When the athlete requests a plan change or reports a material change, such as
an injury, use the planning workflow to assess the named goal and propose
updates. Get approval before editing the plan.

For plan creation or requested revisions, follow
[the planning workflow](./references/planning.md).

## Plan document

The athlete follows the plan, so keep its file concise and actionable. Use one
Markdown file per goal in a location the athlete provides or already uses.
Ask before choosing a location when none is clear.

Keep the goal, brief relevant context and training rules, dated schedule,
reusable routines, progression criteria, and a compact log when requested.
Define each routine once. Do not repeat the full athlete profile or routine
details in every week.

Put detailed analysis, sources, and explanations in the chat or the relevant
skill reference. Keep safety information and material uncertainty clear when
they affect a decision.

## Athlete data

Use `zepp` and `strava` data when a plan or requested revision depends on
recent training and those sources are available. Ask before refreshing Zepp
data. If data is unavailable, use the athlete's answers and state what is
missing. Do not invent measurements or completed sessions.

## Source handling

The book references summarize supplied Markdown conversions. The Overcoming
Gravity reference also identifies sections selectively checked against a
second-edition EPUB; other passages remain conversion-based. The trail-running
reference summarizes an individual athlete's account, not a validated general
training guide. The references tag statements as source content, inference,
or gap. Keep those tags visible when you pass advice to the athlete. The
conversions lack figures, tables, and videos. If source material is missing,
say so and avoid presenting unverified details as the source's advice.
Summarize in your own words rather than reproducing extended copyrighted text.
