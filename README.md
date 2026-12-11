# NLP-Group

AIT203 Natural Language Processing — group project workspace.

## Project scope (provisional)
Educational English symptom-text urgency classification prototype. The proposed labels are `self_care`, `see_doctor`, and `emergency`. This is not a clinical triage service, diagnosis tool, or substitute for professional medical advice. Labels and performance have not been clinically validated.

## Responsibilities
| Member | Responsibilities |
| --- | --- |
| ZZ | Corpus collection; introduction, literature review, conclusion |
| KU | Corpus collection; data preprocessing; NLP model and application logic |
| YJ | Corpus collection; chatbot GUI and integration; report and analysis |

## Repository layout
- `corpus/raw/`: source datasets (local only until approved for redistribution).
- `corpus/processed/`: generated datasets and splits.
- `nlp/`: student-written preprocessing, training, evaluation, and prediction modules.
- `models/`: local trained model artifacts.
- `results/`: local experiment outputs.
- `chatbot/`: user interface and integration.
- `docs/`: internal development notes.

## Development sequence
1. Confirm data schema and label guidelines.
2. Use available corpus to develop a prototype preprocessing and evaluation pipeline.
3. Compare candidate models using appropriate validation; choose a model based on evidence.
4. Merge independently collected corpora, check labels and duplicates, and retrain.
5. Evaluate on held-out data and connect the prediction interface to the chatbot.

The model, dependencies, GUI framework, and final interface are not yet selected. No training results are claimed.

## Getting started
Clone the repository, create an isolated Python environment, and coordinate dependencies with the group. Add only dependencies actually used to requirements.txt. Keep data and model artifacts local unless the group verifies privacy, licensing, and redistribution permissions.

## Academic integrity
This repository scaffold is for internal coordination only. Students must author the assessed code, report, presentation and demo themselves, following the coursework rules. Do not submit generated scaffolding or planning text as assessed work.
