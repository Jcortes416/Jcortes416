# Engineering & Research Portfolio

A curated overview of Jessie Cortes's development from applied ML experimentation to intelligent systems research. This index documents project scope, not claims of production validation or original authorship of third-party models.

## University of Toronto Artificial Intelligence coursework (2024)

[Artificial Intelligence Certificate](https://learn.utoronto.ca/programs-courses/certificates/artificial-intelligence) — University of Toronto, School of Continuing Studies. Selected coursework and capstones, separate from current Goodness Technology research.

| Project | Original experimental scope | Recorded evidence |
| --- | --- | --- |
| Breast-cancer classification | Student-designed four-layer LSTM vs. two AI-assisted model configurations on Wisconsin Diagnostic Breast Cancer | 96.49% accuracy and 0.958 F1 (171 evaluation records; validation reused); not clinical validation |
| Flower classification | Frozen and fine-tuned VGG16, classifier and learning-rate experiments | 87.36% highest observed test accuracy vs. 82.61% baseline (repeated test-set evaluation) |
| Hotel review intelligence | Classical ML, transformer sentiment models, score regression, topic modeling and LangChain chatbot | Random forest score regression MAE 1.1873; sentiment data overlap invalidates generalization claims |
| Convolutional VAE | Shapes3D encoder/decoder, latent traversal and reconstruction | 144,000 training examples, 30 epochs, 2D latent space; training results only |
| Probabilistic Wumpus World | Grid-world simulator, belief states and agent experience collection | 4 × 4 world and 13 belief-state planes; saved traces |
| Lecture assistant | Media-to-text pipeline with Whisper plus GPT-based question answering | Coursework prototype; retrieval reliability limitation documented |
| Keras regression | Dense model comparison, training and cross-validation | Recorded baseline MSE 34.51 and MAE 3.58 from separate fits |

### Subsequent reproducibility experiment

The independent breast-cancer benchmark compared majority prior, logistic regression and MLP with a stratified 70/30 split; preprocessing was fitted within training folds and model selection used five-fold training CV. Logistic regression achieved 97.08% accuracy, 0.9975 ROC-AUC, and 93.75% malignant recall on 171 held-out records. Two executions returned identical results. This is a modern CPU experiment, not a rerun of the historical LSTM.

Coursework figures are recovered from historical notebook output rather than independent reproductions. The public profile summarizes model behavior honestly; the raw archive should undergo publication review before further distribution.

## Supporting practice notebooks

The 17 earlier notebook collections are primarily foundational exercises and integrations. They document model APIs, preprocessing, experimental basics, and deployment rather than original pretrained models or independent research projects. Legacy source repositories remain private and any further sharing of the archive is subject to attribution, data and credential review.

| Track | Experiments | Skills |
| --- | --- | --- |
| Deep learning (1) | Keras architecture depth/width and hyperparameter comparisons | Dense regression, scaling, training, MSE evaluation |
| Language (5) | Conversational NLP, sentence embeddings, summarization, translation, combined summarization/translation | Model integration, semantic similarity, pipeline composition |
| Vision (5) | Captioning, zero-shot classification, object detection, visual QA, image retrieval | Multimodal inference and retrieval |
| Speech/audio (5) | Whisper baseline, interactive demo, long-form transcription, TTS, zero-shot audio classification | Audio preprocessing, inference, interactive demos |
| Deployment (1) | Hugging Face Spaces and Gradio client | Model serving and API integration |

The Keras notebook contains model fitting and evaluation; several language and deployment notebooks contain pretrained-model inference and integration. Other entries are classified by their repository documentation and notebook filenames. The separate modern smoke suite recorded 17/17 successful checks of the tested paths. This verifies basic execution, not historical training results or generalization performance.

## Selected engineering and research directions

| Showcase | Problem | Methods and skills | Evidence status |
| --- | --- | --- | --- |
| AI runtime assurance | How can autonomous software check a proposed action before execution? | Policy validation, evidence assessment, risk and test design | Research direction; [Goodness Technology](https://goodness-tech.com/) |
| Neural model evaluation | How can models assess the coherence of generated text? | Neural architectures, local-learning research, evaluation methodology | Research direction; no benchmark claim here |
| Robotics and motion validation | How can an autonomous system reason about safe navigation? | Simulation, sensor integration, control boundaries and validation | [Public research showcase](https://goodness-tech.com/) |
| Scientific reasoning | How can computational systems compare hypotheses and decide what evidence to collect? | Experimental design, algorithmic reasoning, reproducible baselines | Independent experimental research direction |
| Computational epistemology | How can reasoning systems recognize limitations of their own observations? | Hypothesis spaces, uncertainty and information acquisition | Independent experimental research direction |
| Human-centered applications | How can software encourage real-world community participation? | Product architecture, interface design and full-stack integration | [Friends Zone](https://friendszn.com/) |

No proprietary implementation, internal benchmark data or private repository code is published here. The research directions are summaries of areas of work; detailed source releases require review.

## Evidence and release standards

- Cite models, datasets, papers and tutorial sources; distinguish adaptation from original contribution.
- Prefer minimal examples with public or synthetic inputs, documented environment and reproducible tests.
- Report baselines, failures, limitations and evaluation protocols.
- Inspect notebook cells, embedded outputs, metadata and Git history for secrets, personal data and copyrighted material before releasing a clean copy.
- Keep proprietary repositories private unless publication is explicitly approved.

[Back to profile](../README.md)
