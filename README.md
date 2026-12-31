<p align="center">
  <img src="docs/logo.png" alt="Digitscope logo" width="120">
</p>

<h1 align="center">Digitscope</h1>

<p align="center">
  <b>Draw a digit with your mouse and watch a real neural network read it, live.</b><br>
  A single-page web app that runs a trained MNIST network entirely in your browser.
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="Digitscope reading a hand-drawn 3: the drawing canvas, the network view and the probability bars" width="760">
</p>

## Why Digitscope

Most "digit recognizer" demos show you an answer and nothing else. Digitscope shows the whole path: what you drew, what the network actually sees after preprocessing, which hidden neurons fired, and how confident it is in every digit from 0 to 9. There is no server, no framework and no install. The weights live inside the page, so every number you see is computed on your device as you draw.

## Features

- **Draw with the mouse:** a 320×320 black canvas with white ink. Touch screens work too.
- **Reads as you draw:** the prediction updates while you draw, and nothing runs until the first stroke.
- **See what the network sees:** your drawing is cropped, centered and shrunk to the 28×28 grid the network takes as input, shown live in the network view.
- **Live network view:** all 128 hidden neurons grow and brighten with their activation. Lines show the strongest connections, **green** for positive weights and **red** for negative ones.
- **Output layer:** the 10 output neurons swell with their probability, and the winning digit is highlighted.
- **Softmax bars:** a probability for every digit, plus the predicted digit and its confidence.
- **Accuracy shown up front:** the header displays the model's accuracy on the MNIST test set (97.6%).
- **One file:** the whole app, weights included, is a single `index.html`.

## Run it

No install and no build step.

1. Download or clone this repository.
2. Open `index.html` in any modern browser.
3. Draw a digit from 0 to 9 in the box, filling most of it.

Prefer a local server? From the project folder run `python -m http.server` and open `http://localhost:8000`.

The page loads two fonts (Space Grotesk and JetBrains Mono) from Google Fonts. Offline, it still works and falls back to your system fonts.

## Using Digitscope

| What | How |
| --- | --- |
| Draw | Hold the mouse button (or your finger) down on the black box and draw. |
| Get the best result | Draw one digit and fill most of the box. |
| Start again | Click **Clear**. The network view and bars reset. |
| See why it chose a digit | Look at the bright hidden neurons and the thick lines into the glowing output neuron. |

## Privacy

Nothing leaves your device. The page makes no requests except the Google Fonts stylesheet, and it has no analytics, no account and no backend. Your drawing is never uploaded or stored.

## How it works

```
 canvas ──► threshold ──► crop to digit ──► pad to square ──► shrink to 28×28
                                                                   │
                                           recenter by center of mass, scale to 0–1
                                                                   ▼
        input (784) ──► hidden (128, ReLU) ──► output (10, softmax) ──► prediction
```

1. **Preprocessing** follows the standard MNIST recipe. Pixels brighter than a small threshold mark the digit, a bounding box is cropped around them, padded to a square, and resized. The result is shifted so its center of mass sits in the middle of the 28×28 grid, then normalized to values between 0 and 1.
2. **Hidden layer:** each of the 128 neurons takes a weighted sum of the 784 input pixels, adds a bias, and applies ReLU (negative values become 0).
3. **Output layer:** each of the 10 neurons takes a weighted sum of the 128 hidden activations. **Softmax** turns those 10 scores into probabilities that add up to 100%.
4. **Visualization:** hidden neurons are scaled by activation relative to the strongest one. The lines drawn are the strongest connections only (the top 8 incoming weights per hidden neuron and the top 6 per output), because drawing all 101,632 would be unreadable.

## Project structure

```
Digitscope/
├── index.html         The whole app: styles, drawing canvas, preprocessing,
│                      forward pass, network view and the trained weights
├── assets/            Logo, tab icons (favicon, apple-touch-icon)
└── docs/              README images
```

## Limitations

- **Small model:** a 2-layer perceptron reaches 97.6% on MNIST, which is below what a convolutional network achieves. It can misread sloppy, thin or off-center digits.
- **MNIST style:** it was trained on handwritten digits in the MNIST style, so unusual shapes (a crossed 7, a serifed 1, a very slanted 4) may confuse it.
- **One digit at a time:** it classifies the whole canvas as a single digit.
- **Simplified network view:** it draws only the strongest connections and does not animate signals moving through the layers.
- **No eraser or brush size:** there is one pen width and a **Clear** button.
- **Training code not included:** the trained weights are embedded in `index.html`, but the script that trained them is not in this repository.

## Ideas for later

- Add an eraser and an adjustable brush size
- Show the training script so the weights can be reproduced
- Compare this network with a small convolutional one

## Built by

Made by [@uzzielaslam05-maker](https://github.com/uzzielaslam05-maker) as a portfolio project.
