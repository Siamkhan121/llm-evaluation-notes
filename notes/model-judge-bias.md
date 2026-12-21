# Model-as-Judge Bias

Using a language model to grade other models' answers is cheap and
scales well, but the judge is itself a model with preferences.

## Common bias sources

- **Position bias** - in pairwise comparisons, judges may favor the
  answer shown first (or second), regardless of content.
- **Verbosity bias** - longer answers can score higher even when the
  extra text adds no information.
- **Self-preference** - a judge may rate outputs from its own model
  family more highly than equally good alternatives.
- **Style over substance** - confident formatting, headings, and
  bullet points can mask factual errors.
- **Rubric sensitivity** - rewording the grading rubric can change
  scores, so the rubric is part of the measurement instrument.

## Mitigations

1. Randomize answer order, and grade each pair in both orders.
2. Keep rubrics specific: grade correctness, completeness, and
   clarity separately instead of one overall score.
3. Validate the judge against a human-labeled sample and report
   agreement, not just the judge's scores.
4. Blind the judge to which model produced each answer.
5. Publish the judge model, version, prompt, and temperature.

A model judge is a measurement tool. Like any tool, it needs
calibration before its readings mean anything.
