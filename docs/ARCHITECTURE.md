# Architecture

## MVP stack

- Mobile-first PWA for prototype; React Native / Swift-Kotlin later if sensor APIs require native precision.
- DeviceMotion / Generic Sensor APIs where available; fallback to native wrapper for iOS/Android.
- Local-first session capture with explicit consent before cloud sync.
- Backend: Supabase/Postgres or Firebase for accounts, episode history, clinician-reviewed protocol versions.
- Analytics: privacy-preserving event stream for funnel, angle deviation, completion, outcomes, red-flag escalations.

## Core modules

1. Triage engine: deterministic checklist and red-flag routing.
2. Protocol engine: maneuver steps, target angles, durations, side/canal variants, versioning.
3. Sensor engine: calibration, smoothing, phone orientation mapping, deviation scoring.
4. Voice coach: offline prompts, accessible instructions, countdowns.
5. Outcome tracker: post-session checks and recurrence trend.
6. Clinician console: protocol review, de-identified performance, export templates.

## Sensor strategy

- Calibrate phone orientation relative to user body/head before starting.
- Use gyroscope + accelerometer fusion; smooth jitter; show confidence.
- Score against coarse clinical targets instead of false precision: aligned, adjust left/right/up/down, unstable.
- Validate with therapist-observed sessions and a simple external angle reference before claims.

## Observability

- Funnel events: triage_started, red_flag_triggered, calibration_success, maneuver_started, step_completed, session_completed, outcome_check_completed.
- Safety telemetry: abandon points, red-flag categories, adverse-event reports.
- Quality telemetry: device model, sensor availability, calibration failures, median deviation by step.

## Privacy/security

- Treat symptom records as sensitive health-adjacent data.
- Minimize PII; encryption in transit and at rest; clear export/delete.
- No sale of health data.
- If moving into covered-provider workflows, plan HIPAA-grade controls and BAA support.
