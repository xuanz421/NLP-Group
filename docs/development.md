# Internal development checklist

## Corpus coordination
- [ ] Each member collects an independent corpus.
- [ ] Confirm common text and severity fields; retain source, original labels and annotation provenance where available.
- [ ] Check redistribution permissions and remove identifying information before sharing.
- [ ] Review inconsistent labels and duplicates across sources.

## KU: prototype
- [ ] Inspect available corpus and confirm schema.
- [ ] Establish reusable preprocessing.
- [ ] Create leakage-aware training, validation and test splits.
- [ ] Fit feature extraction on training data only.
- [ ] Implement a baseline and compare suitable alternatives.
- [ ] Record evaluation methodology, per-class metrics and confusion matrix; examine missed emergency labels.
- [ ] Agree on an input/output interface with YJ.

## Final integration
- [ ] Merge the approved corpora and repeat validation.
- [ ] Train the selected model and evaluate on held-out examples.
- [ ] Test normal, ambiguous and edge-case inputs.
- [ ] Integrate with the chatbot; clearly disclose educational limitations.
- [ ] Provide actual experiment evidence to the report author.

These are proposed internal engineering tasks, not additional coursework requirements. No task is marked complete without evidence.
