# ASL Fingerspelling Recognition

Turning American Sign Language fingerspelling into text, using hand, lip and
arm landmarks from Google's Kaggle competition dataset.

**Status: in progress.** The data pipeline is finished. Model training is next.

## Done so far
- Explored the data: about 67,000 videos stored as MediaPipe landmarks
- Kept 67 useful points out of 543 per frame (hand, lips, arms)
- Mirrored left-handed signers so the model sees one kind of hand
- Normalised by body size, so distance from the camera matters less
- Converted all 68 files into a 2.88 GB training cache

## Next
1. BiLSTM + CTC baseline
2. 1D CNN + BiLSTM
3. Conv + Transformer
4. Compare all three on signers the model has never seen

## Built with
Python, NumPy, pandas, Kaggle, and Claude for code and explanations.

Data: Google - American Sign Language Fingerspelling Recognition (Kaggle).
The dataset is not included in this repo.
