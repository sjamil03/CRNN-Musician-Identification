# Machine Learning for Musician Identification  
### Hierarchical Composer and Performer Classification in Classical Piano Audio

This repository contains the code, dataset structure, and documentation for a machine-learning system that performs **hierarchical composer and performer identification** from classical piano recordings using audio-based features and a Convolutional Recurrent Neural Network (CRNN).

The project focuses on capturing expressive performance characteristics such as articulation, phrasing, dynamics, and timing—rather than relying on conventional audio fingerprinting techniques.

---

## Project Overview

Traditional music recognition systems primarily identify recordings based on acoustic fingerprints. In contrast, this project explores **stylistic and interpretive cues** in musical performances to:

1. Identify the **composer** of a classical piano recording  
2. Refine the prediction to identify the **performer** within the predicted composer class  

To support this goal, we propose a **hierarchical classification pipeline** in which broad compositional traits are learned first, followed by finer performer-specific expressive nuances.

---

## Dataset Description

The dataset consists of **curated classical piano recordings** collected to specifically support **performer-level classification**. In order to train & test the dataset as a whole, they need to be individually downloaded and regrouped under a single folder. To run the algorithm, 'root_directory' will need to be changed to the file directory within the code.

## Folder Hierarchy 
1. **Composers:** Beethoven, Chopin, Debussy, Lizst, Mozart (chosen for extensive repertoires)
2. **Piece Title:** Five selected pieces per composer that have many publicly available performance interpretations
3. **Performer Audio:** Collection of .wav audio files, representing different performer interpretations

### Key Characteristics
- **Instrument:** Solo classical piano  
- **Source:** Publicly available recordings (e.g., YouTube, archival sources)  
- **Scope:** Multiple composers and multiple performers per composer  
- **Labeling:** Hierarchical composer → performer annotations  

This dataset was designed to:
- Preserve **composer–performer relationships**
- Enable **hierarchical classification**
- Support modeling of **expressive performance cues**


