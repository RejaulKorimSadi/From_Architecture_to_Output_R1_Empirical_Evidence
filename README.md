# From Architecture to Output

**Testing the Structural Origins of Hallucination and the Amplifying Role of Data**

Md. Rejaul Korim Sadi, Toufiqur Rahman Tasin, Golam Mostofa Naeem

Paper: [arXiv:2606.07537](https://arxiv.org/abs/2606.07537)

This repository holds the data and code for the paper. It tests whether a hallucination can be traced to one part of a language model, using only the text that goes in and comes out.

Datasets: Study 1 on [Hugging Face](https://huggingface.co/datasets/rejaulkorimsadi/attention-ablation-test) and [Kaggle](https://www.kaggle.com/datasets/mdrejaulkorimsadi/attention-ablation-test); Study 2 on [Hugging Face](https://huggingface.co/datasets/rejaulkorimsadi/commitment-test-llm-hallucination) and [Kaggle](https://www.kaggle.com/datasets/mdrejaulkorimsadi/commitment-test-llm-hallucination).

## Main results

| Study | Test | Result |
|---|---|---|
| 1a | Free recall, Pythia-2.8B vs. Mamba-2.8B, 200 questions | 3 correct each |
| 1b | Planted false statement repeated, same pair, 666 items | 650 vs. 566 (exact McNemar p = 2.5e-20) |
| 2 | Answers with a later error, before and after the first wrong fact is corrected | 92.5% to 48.1% (n = 106) |
| 2, control | Error-free answers after a correct fact vs. a different wrong fact | 54.6% vs. 60.8% (n = 97, p = 0.38) |

Removing attention did not change free recall, but it did change how often a planted falsehood was repeated. Swapping in another wrong fact helped about as much as the correct one, so the gain in Study 2 does not show that the model knew the right answer.

## Folders

| Folder | Contents | Paper section |
|---|---|---|
| [`study1_architecture/`](study1_architecture/) | Pythia vs. Mamba at matched data and scale: free recall (1a), context conflict on 14 models (1b) and the 1b pilot | Section 4, Appendix B |
| [`study2_prefix_repair/`](study2_prefix_repair/) | Prefix substitution on 111 erroneous answers from three models | Section 5, Appendix A |
| [`companion_study/`](companion_study/) | Anonymised data and code of the companion study | Section 6 |
| [`figures/`](figures/) | Scripts that draw Figures 1 to 4, and the plotted values | all |
| [`earlier_gpt2_study/`](earlier_gpt2_study/) | GPT-2 notebooks from the first version of the paper | not in the current paper |

## Reproduce the numbers

You need Python 3.10 or later. No GPU is needed, because the raw model outputs are included.

```
pip install -r study1_architecture/requirements.txt
pip install scipy statsmodels scikit-learn pandas matplotlib
```

Each folder's README lists its files and the commands that reproduce its numbers.

## Cite

```bibtex
@misc{sadi2026architecture,
  title         = {From Architecture to Output: Testing the Structural Origins of Hallucination and the Amplifying Role of Data},
  author        = {Sadi, Md. Rejaul Korim and Tasin, Toufiqur Rahman and Naeem, Golam Mostofa},
  year          = {2026},
  eprint        = {2606.07537},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL}
}
```

## Licence

Code is under the MIT licence and data files are under CC BY 4.0. SimpleQA questions and gold answers come from OpenAI's SimpleQA benchmark (MIT licence).
