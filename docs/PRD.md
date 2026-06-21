# Product Requirements Document

## Product name

Unspin

## Objective

Help users with likely benign positional vertigo complete a clinically-reviewed repositioning maneuver more accurately and confidently at home, while safely escalating red flags.

## ICP

- Primary: recurring vertigo sufferers searching “vertigo cure,” “Epley maneuver,” “vestibular migraine treatment,” or “vertigo cause.”
- Secondary: caregivers assisting older adults.
- B2B: vestibular PTs/ENT clinics wanting remote adherence and patient education.

## Jobs to be done

1. When the room is spinning, I want immediate guidance so I can stop panicking and try the right next step.
2. When I follow Epley, I want angle feedback so I know I am doing it correctly.
3. When symptoms are risky or atypical, I want to know I should seek care instead of self-treating.
4. When attacks recur, I want a record and rehab plan I can share with a clinician.

## MVP scope

- Red-flag triage: stroke/neuro symptoms, new severe headache, trauma, fainting, hearing loss, chest pain, pregnancy/neck/back limitations, first episode guidance.
- Intake: symptom triggers, side clues, prior diagnosis, nausea severity, mobility constraints.
- Maneuver guidance: posterior-canal Epley initially; sensor-based head/torso alignment targets for 45° and 90° positions.
- Voice prompts and large, high-contrast UI.
- Session record: selected side, completion, angle deviation, duration, post-session symptoms.
- Rehab progression: Brandt-Daroff / gaze stabilization education only after clinician review.
- Clinician review panel in docs and app.

## Non-goals for MVP

- Diagnosing every cause of vertigo.
- Replacing clinicians.
- Treating vestibular migraine.
- Automated medical claims without regulatory review.
- Telehealth marketplace before conversion proof.

## Metrics

- Activation: % completing triage and starting maneuver.
- Completion: % finishing all positions.
- Precision: median angular deviation from target.
- Outcome: self-reported improvement at 30 min / 24 hr.
- Safety: red-flag escalation rate, adverse-event reports.
- Revenue: paid session conversion, repeat purchase, subscription attach.

## Data model

- User: consent, age range, recurrence history, prior diagnosis, device type.
- Episode: timestamp, symptoms, trigger, side/canal hypothesis, red flags.
- ManeuverSession: protocol, target angles, actual sensor series, completion, deviation score.
- OutcomeCheck: symptom score, nausea score, ability-to-function score, escalation.
- ClinicianReview: protocol version, reviewer, contraindication updates.

## AI / model strategy

- MVP: rules-first clinical decision tree; no black-box diagnosis.
- AI assist: summarizing user episode history for clinician export, natural-language education, retrieval from approved clinical content.
- Avoid: autonomous diagnosis, unsupported claims, and medical advice generation outside reviewed protocols.

## Acceptance criteria

- A user can complete the entire guided flow one-handed or with a helper.
- App clearly says when not to self-treat.
- Sensor calibration explains how to hold/strap the phone.
- All medical copy has review status and version.
- Prototype demo includes realistic KPI/dashboard data.
