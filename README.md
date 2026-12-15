# Smriti Kavach

> *Smriti* means memory. *Kavach* means shield. Together — a shield made of memory.

An on-device health and safety flight recorder for the moments when nobody is watching.

---

## The Problem

When something goes wrong with someone's health, the first few minutes decide everything — and that's exactly when no one is around.

A solo rider crashes on an empty road at midnight. An elderly person falls at home and can't reach their phone. A patient leaves a doctor's appointment and two hours later can't remember whether the dosage was "twice a day" or "twice a week."

These aren't edge cases. In India, they happen every day — to riders, to seniors living alone, to caregivers managing someone else's health, and to gig and field workers with no one checking in on them.

The gap isn't technology. It's that existing tools either require the cloud, drain the battery, or only work when you're already paying attention.

---

## What Smriti Kavach Does

Think of it as a **personal flight recorder that lives entirely on your phone** — no cloud, no subscription, no data leaving the device.

Low-power sensors quietly watch for moments that matter. A rolling encrypted buffer holds the last 60–120 seconds of context. Nothing is saved permanently unless something actually triggers it.

### Guard Mode — when you can't speak for yourself

If the phone senses a crash or a fall — sudden impact followed by stillness — it calmly asks:

> *"Are you okay?"*

A short countdown begins. If there's no response, it automatically:
- Alerts your chosen family or emergency contacts
- Sends your live location
- Attaches an audio clip of the last 60 seconds
- Includes a short AI-written summary of what happened, so the person receiving the alert already has context before they call back

### Recall Mode — when memory isn't enough

After a doctor's visit, a user can ask in plain language:

> *"What did the doctor say about my dosage?"*
> *"What were the diet restrictions?"*

The app finds the right moment in the recording, answers the question, and plays back the exact audio clip — so people can verify what was actually said, not just what they think they remember.

---

## How the Phone Does the Work

The design is deliberately tiered so it doesn't kill your battery or overheat your phone.

| When | What runs |
|------|-----------|
| Always | Accelerometer, gyroscope, barometer, activity recognition, and a small sound-event model |
| On trigger | Voice-activity-gated speech transcription and camera keyframes |
| On demand (short bursts) | A local language model and vision-language model for summaries and question answering |

The entire flow works in **airplane mode**. No internet required, ever.

We're building this with real battery, temperature, and memory metrics visible in the app itself — because if we're making a claim, we should be willing to show the numbers.

---

## Who It's For

The same engine serves several kinds of everyday users:

- **Riders and daily commuters** who travel alone on roads with no witnesses
- **Seniors and their caregivers** managing health remotely or from a distance
- **Patients** who want to actually verify what the doctor said
- **Gig workers and field staff** whose workday has no safety net

Because everything stays on the device, health conversations remain completely private — not stored, not sold, not analysed by anyone.

---

## Prototype Scope

What we're building first:

1. **Crash and fall detection** with a false-alarm-resistant confirmation step — it asks before it acts
2. **Voice-gated audio memory** with exact-clip retrieval for natural-language questions
3. **A live status panel** showing battery draw, temperature, and which processing tier is currently active

---

## Project Status

🛠️ Early prototype in development.

---

## Contributing

This is a solo-built prototype for now. If you're interested in collaborating, feel free to open an issue or reach out directly.

---

## License

To be decided.
