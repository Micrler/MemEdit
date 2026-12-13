# (AAAI 2027)MemEdit: A Benchmark for Knowledge Editing with Long-Term Conversational Memory

This repository contains the MemEdit dataset construction code and the implementation of UniMem. MemEdit is designed to evaluate whether language models can jointly use long-term conversational memory and edited factual knowledge.

## MemEdit Dataset

will coming soon

## Repository Contents

### Dataset

- `dataset/MemEdit_subset.7z`:contaains the 500-example MemEdit subset included with the supplementary material.

### UniMem core

- `method/__init__.py`: exposes the evidence-bank classes and construction function as the `method` package interface.
- `method/evidence_bank.py`: converts conversation sessions and knowledge edits into a unified evidence bank.
- `method/evaluate_bench.py`: runs retrieval, question answering, and evaluation for the supported MHQA-Edit tasks.

### Shared Utilities

- `src/__init__.py`: marks `src` as a Python package.
- `src/config.py`: defines shared command-line arguments for dataset and model selection.
- `src/llm_answer.py`: provides wrappers for local Hugging Face models and OpenAI-compatible APIs.
- `src/process_data.py`: loads benchmark data and provides basic local-model question-answering helpers.
- `src/process_question.py`: decomposes multi-hop questions, retrieves relevant edits, and evaluates stepwise answers.
- `src/build_test.py`: provides an earlier utility for extracting benchmark-related triples from a Wikidata dump.

### MemEdit Dataset Construction

- `build_dataset/build_dataset.py`: extracts Wikidata triples for relations used by the benchmark and writes them to TSV files.
- `build_dataset/triple_class.py`: extracts English entity metadata from a compressed Wikidata dump.
- `build_dataset/read_parquet.py`: inspects Wikidata relation statistics, labels, and multi-answer relations.
- `build_dataset/find_chain.py`: builds Wikidata indexes and samples multi-hop relation chains.
- `build_dataset/chain2question.py`: generates natural-language questions from sampled knowledge chains.
- `build_dataset/can_llm_answer.py`: checks whether an LLM can answer generated questions before they are used in the dataset.
- `build_dataset/generate_edit_fact.py`: creates counterfactual knowledge edits and their corresponding answers from relation chains.
- `build_dataset/generate_multi_turn_dialog.py`: expands seed sentences into multi-turn conversations.
- `build_dataset/build_longmemeval_dataset.py`: combines LongMemEval conversations with Wikidata facts to construct memory-and-edit examples.
- `build_dataset/expand_base_dataset.py`: builds the base dataset fields for memory, editing, and joint memory-edit questions.
- `build_dataset/trim_dataset.py`: reduces the base dataset using relation and subject caps while preserving sample order.
- `build_dataset/add_interference.py`: adds distractor conversations involving the edited subject and the old or new answers.
- `build_dataset/patch_memory_edit_question.py`: regenerates memory-edit questions that accidentally reveal the memory answer.
- `build_dataset/patch_locality_generality.py`: adds locality questions and paraphrased generality questions.
- `build_dataset/patch_memory_edit_generality.py`: adds paraphrases of memory-edit questions while preserving indirect references.
- `build_dataset/test_locality.py`: performs a standalone locality accuracy check.
- `build_dataset/_analyze_dataset.py`: reports dataset statistics, field coverage, and sample previews.
- `build_dataset/_simulate_trim.py`: estimates the effect of trimming parameters without modifying the dataset.

### Other Files

- `requirements.txt`: lists the Python dependencies.
- `README.md`: provides an overview of the repository and its files.

## Setup

```bash
pip install -r requirements.txt
```

## Quick Start

Run the evaluator on the included subset:

```bash
python method/evaluate_bench.py --data dataset/MemEdit_subset.json --task all --run_llm --llm_name llama3.1-8b
```