# LLM Evaluation Notes

Notes on how to evaluate large language models carefully, and how
evaluation can go wrong. No benchmark results are reported here;
this repo is about method.

## Questions to ask of any evaluation

1. **What capability is actually being tested?** A multiple-choice
   score mixes knowledge, reasoning, and test-taking format skills.
2. **Could the test data be in the training data?** Contamination
   inflates scores and is hard to rule out for public benchmarks.
3. **How sensitive is the score to the prompt?** Small wording or
   ordering changes can move results more than model changes do.
4. **Who or what is judging?** Human raters disagree; model judges
   can favor longer, more confident, or self-similar answers.
5. **Can someone else reproduce it?** Prompts, decoding settings,
   model version, and scoring code all need to be recorded.

## Structure

- `notes/` - one evaluation topic per file.
