# Waste Sorter ♻️

Show it one piece of waste and it names the material.

An image classifier that sorts waste into six classes: cardboard, glass, metal, paper, plastic and trash. It fine-tunes a pretrained EfficientNetB0 on a Colab T4 GPU and comes with a Gradio demo.

## Results

| Test accuracy | Macro F1 | Test images |
|---|---|---|
| 92.7% | 0.928 | 505 |

| Class | Precision | Recall | F1 | Images |
|---|---|---|---|---|
| Cardboard | 0.974 | 0.926 | 0.949 | 81 |
| Glass | 0.938 | 0.910 | 0.924 | 100 |
| Metal | 0.857 | 0.951 | 0.902 | 82 |
| Paper | 0.934 | 0.958 | 0.946 | 119 |
| Plastic | 0.915 | 0.896 | 0.905 | 96 |
| Trash | 1.000 | 0.889 | 0.941 | 27 |

## Demo

I tried one example of each class, and the top answer was right all six times. Six examples are a quick check, not a measure of accuracy.

**Plastic (88%)**
![Water bottle classified as plastic](assets/plastic.png)

**Metal (79%)**
![Drink cans classified as metal](assets/metal.png)

**Glass (81%)**
![Glass jar classified as glass](assets/glass.png)

**Trash (42%, with plastic close behind at 39%)**
![Sweet wrappers classified as trash](assets/trash.png)

**Paper (70%)**
![Newspaper pages classified as paper](assets/paper.png)

**Cardboard (99%)**
![Flattened box classified as cardboard](assets/cardboard.png)

## Data

[TrashNet](https://www.kaggle.com/datasets/feyzazkefe/trashnet) from Kaggle: 2,524 images after removing exact duplicates. Check its licence and cite it before reuse.

## How it learns

- Images are split with each class in proportion: 20% for testing, then 15% of the rest for validation.
- Training images are randomly cropped, rotated and colour-shifted.
- Rarer classes get more weight in the loss.
- It trains for 8 epochs and keeps the one with the best validation macro F1 (0.935).

## Run it

1. Open `waste_sorter.ipynb` in Google Colab.
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Choose **Runtime > Run all**.
4. Open the public link and upload a photo of one item.

## Files

- `waste_sorter.ipynb`: data preparation, training, testing and demo
- `model.pt`: trained weights
- `results.json`: test scores and confusion matrix
- `assets/`: example results

## Limitations and next steps

- It always picks one of the six classes, even for something else.
- Trash has few examples, so more photos of it should help.
- It has not been properly tested on cluttered backgrounds or several items at once.
- Results come from one training run.

**Author:** Ma'ajo Lawasanjo Nathan · [LinkedIn](https://www.linkedin.com/in/maajo-lawasanjo-nathan/)
