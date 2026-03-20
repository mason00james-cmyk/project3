# project3
project 3 yolo

========================================
Project 3: Attention and Transformers
CSCI 493 — README
========================================
 
REQUIREMENTS
------------
Python 3.12
PyTorch 2.5.1 (with CUDA recommended, CPU also works)
matplotlib
sacrebleu
 
Install dependencies:
  py -3.12 -m pip install torch matplotlib sacrebleu
 
FILES
-----
part1_attention.py  — Seq2Seq + Bahdanau Attention (Part 1: hyperparameter tuning + attention visualization)
part2_multihead.py  — Seq2Seq + Multi-Head Attention (Part 2: head count comparison + head visualization)
utils.py            — Shared helper functions (data loading, vocab, BLEU, plotting)
 
HOW TO RUN
----------
1. Place fra.txt in a folder called data/ inside the same directory as the scripts.
   IMPORTANT: fra.txt must be the raw Tatoeba English-French file with tab-separated
   sentence pairs. Each line should be: English [TAB] French [TAB] Attribution
 
2. Run Part 1 (Bahdanau Attention):
     py -3.12 part1_attention.py
 
3. Run Part 2 (Multi-Head Attention):
     py -3.12 part2_multihead.py
 
Plots will be saved automatically to a ./plots/ folder in the same directory.
 
NOTE ON py -3.12
----------------
The -3.12 flag explicitly tells Windows to use Python 3.12 instead of any
other Python version that may be installed. This project was developed and
tested on Python 3.12. To see all installed Python versions run:
     py --list
 
EXPECTED RUNTIME
----------------
Part 1: ~20-30 minutes on GPU (4 configs x 15 epochs)
Part 2: ~20-30 minutes on GPU (4 configs x 15 epochs)
 
NOTES
-----
- Both scripts use GPU automatically if CUDA is available, otherwise CPU.
- Random seeds are fixed (42) so results are reproducible.
- All models are implemented from scratch without using PyTorch built-in attention modules.
- BLEU scores are computed on the first 500 test samples.
