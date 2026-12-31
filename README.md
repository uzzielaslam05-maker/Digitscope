<p align="center">
  <img src="docs/logo.png" alt="Digitscope logo" width="120">
</p>

<h1 align="center">Digitscope</h1>

<p align="center">
  <b>Draw a digit with your mouse and watch a real neural network read it, live.</b><br>
  A single-page web app that runs a trained MNIST network entirely in your browser. No server, no install.
</p>

<p align="center">
  <img src="docs/screenshot.png" alt="Digitscope reading a hand-drawn 3: the drawing canvas, the network view and the probability bars" width="760">
</p>

## Contents

[Why Digitscope](#why-digitscope) · [Features](#features) · [Run it](#run-it) · [Using Digitscope](#using-digitscope) · [Reading the network view](#reading-the-network-view) · [Examples](#examples) · [Privacy](#privacy) · [How it works](#how-it-works) · [The model](#the-model) · [Project structure](#project-structure) · [Customizing](#customizing) · [Limitations](#limitations) · [Troubleshooting](#troubleshooting) · [Ideas for later](#ideas-for-later)

## Why Digitscope

Most "digit recognizer" demos show you an answer and nothing else. Digitscope shows the whole path: what you drew, what the network actually sees after preprocessing, which hidden neurons fired, which connections mattered, and how confident it is in every digit from 0 to 9.

There is no server, no framework and no build step. The trained weights live inside the page, so every number you see is computed on your own device while you draw. It is a small project meant to make a neural network feel less like a black box.

## Features

- **Draw with the mouse:** a 320×320 black canvas with white ink. Touch screens work too.
- **Reads as you draw:** the prediction updates while you draw, and nothing runs until the first stroke.
- **See what the network sees:** your drawing is cropped, centered and shrunk to the 28×28 grid the network takes as input, and that grid is shown live in the network view.
- **Live network view:** all 128 hidden neurons grow and brighten with their activation. Lines show the strongest connections: **green** for positive weights and **red** for negative ones.
- **Output layer:** the 10 output neurons swell with their probability, and the winning digit is highlighted in amber.
- **Softmax probability bars:** a percentage for every digit from 0 to 9, plus the predicted digit and its confidence in large type.
- **Accuracy shown up front:** the header displays the model's accuracy on the MNIST test set (97.6%).
- **Standard MNIST preprocessing:** threshold, crop, pad to square, resize, recenter by center of mass, normalize. The same recipe the training data went through.
- **Dark phosphor theme:** a dark, terminal-style interface that reflows to a single column on narrow screens.
- **One file:** the whole app, weights included, is a single `index.html`.

## Run it

There is nothing to install and nothing to build.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox or Safari).
3. Draw a digit from 0 to 9 in the box, filling most of it.

Prefer a local server? From the project folder run:

```bash
python -m http.server
```

then open `http://localhost:8000`.

> **Note:** GitHub only shows the source code of `index.html`. The app itself runs when the file is opened in a browser, either locally or from a host such as GitHub Pages.

The page loads two fonts (Space Grotesk and JetBrains Mono) from Google Fonts. Offline, everything still works and the page falls back to your system fonts, so spacing can look a little different.

## Using Digitscope

| What | How |
| --- | --- |
| Draw | Hold the mouse button (or your finger) down on the black box and drag. |
| Get the best result | Draw **one** digit and fill most of the box. |
| Draw a digit with several strokes | Lift and press again. The network re-reads after every stroke. |
| Start again | Click **Clear**. The network view and the bars reset. |
| See why it chose a digit | Look at the bright hidden neurons and the thick lines running into the glowing output neuron. |
| Read the exact numbers | Use the bars at the bottom, which show each digit's probability to one decimal place. |

There are no keyboard shortcuts and no settings. The pen has one width.

### Tips for better results

- **Fill the box.** The app crops around your digit and rescales it, but a bigger, clearer digit gives the cleanest 28×28 image.
- **Use one smooth shape per digit.** Very thin strokes or tiny digits lose detail when shrunk to 28×28.
- **Draw in the MNIST style.** Plain handwritten digits work best: a 1 as a single stroke, a 7 without a crossbar, a 4 with an open top.
- **Watch the input grid.** If the small green grid in the network view does not look like your digit, the network will not read it correctly either. Clear and redraw.

## Reading the network view

The middle panel is a picture of the actual computation, not a decoration.

| What you see | What it means |
| --- | --- |
| **Input · 28×28** grid | The exact pixels fed to the network after preprocessing. Brighter green means more ink. |
| **Hidden · 128** dots | The 128 neurons of the hidden layer. A neuron that is **larger and brighter** fired more strongly for this drawing. Dim, small dots barely responded. |
| **Green** lines | Strong connections with a **positive** weight: the source pushes the next neuron up. |
| **Red** lines | Strong connections with a **negative** weight: the source pushes the next neuron down. |
| **Thicker, more opaque** lines | The source neuron is more active, so the connection matters more right now. |
| **Output · 10** circles (0–9) | One neuron per digit. Its **size and glow** follow its probability, and the winner turns amber with its label highlighted. |

Only the **strongest** connections are drawn (the 8 strongest incoming weights for each hidden neuron and the 6 strongest for each output). The network really has 101,632 weights, and drawing all of them would be an unreadable wall of lines.

## Examples

<p align="center">
  <img src="docs/digits.png" alt="Digitscope reading the digits 0, 1, 3, 7 and 8 with 96 to 100 percent confidence" width="760"><br>
  <sub>The digits 0, 1, 3, 7 and 8 and the prediction and confidence for each.</sub>
</p>

<p align="center">
  <img src="docs/network-view.png" alt="Close-up of the drawing canvas and network view while reading a 7" width="760"><br>
  <sub>The canvas and the network view while reading a 7.</sub>
</p>

<p align="center">
  <img src="docs/empty-state.png" alt="Digitscope before anything is drawn" width="760"><br>
  <sub>Before the first stroke the network is idle and the result says "waiting for input".</sub>
</p>

These example images were made by scripting mouse strokes in a headless browser, so they are cleaner than most hand-drawn digits. Your own handwriting will give different confidence values.

## Privacy

Nothing leaves your device.

- The only request the page makes is the Google Fonts stylesheet. There is no other network traffic.
- There are no analytics, no tracking, no account and no backend.
- Your drawing is processed in memory, never uploaded and never stored.

## How it works

```
 canvas ──► threshold ──► crop to digit ──► pad to square ──► shrink to 28×28
                                                                   │
                                      recenter by center of mass, scale to 0–1
                                                                   ▼
        input (784) ──► hidden (128, ReLU) ──► output (10, softmax) ──► prediction
```

**1. Preprocessing** (the `preprocess()` function) turns your drawing into the same kind of image the network was trained on:

1. **Threshold:** pixels brighter than a small cutoff count as ink, and a bounding box is found around them. If there is no ink, nothing runs.
2. **Crop and pad:** the box is cropped from the canvas with extra margin, centered on the digit and padded to a square, so a tall 1 and a wide 0 keep their proportions.
3. **Shrink:** the square is scaled down to 200 px, then to 56×56 with smoothing.
4. **Recenter by center of mass:** the image is shifted so its center of mass sits in the middle of the grid, exactly as in MNIST.
5. **Downsample and normalize:** the final 28×28 grid is scaled to values between 0 and 1, giving a list of 784 numbers.

**2. Hidden layer:** each of the 128 neurons takes a weighted sum of the 784 input pixels, adds a bias and applies **ReLU** (negative results become 0, positive results pass through).

**3. Output layer:** each of the 10 output neurons takes a weighted sum of the 128 hidden activations and adds a bias. **Softmax** turns those 10 scores into probabilities that add up to 100%. The largest one is the prediction.

**4. Rendering:** after every stroke the page redraws the input grid, resizes and brightens the hidden neurons (relative to the most active one), thickens the connections that matter and updates the bars.

## The model

| Property | Value |
| --- | --- |
| Type | 2-layer perceptron (one hidden layer) |
| Layers | 784 inputs → 128 hidden → 10 outputs |
| Hidden activation | ReLU |
| Output activation | Softmax |
| Parameters | 101,770 (101,632 weights and 138 biases) |
| Trained on | MNIST, 60,000 handwritten digits |
| Test accuracy | 97.6% on the MNIST test set |
| Where it lives | Embedded as a JSON object in `index.html` |

The forward pass is plain JavaScript in the `forward()` function: two loops and a softmax. There is no machine learning library and no model file to download.

## Project structure

```
Digitscope/
├── index.html      The whole app: styles, canvas, preprocessing,
│                   forward pass, network view and the trained weights
├── README.md       This file
├── assets/         Logo and tab icons (favicon.ico, favicon-32.png,
│                   apple-touch-icon.png, logo.png, logo-mark.png)
└── docs/           Images used in this README
```

## Customizing

Everything is in `index.html`, so small changes need only a text editor.

| To change | Where to look |
| --- | --- |
| Colors | The CSS variables at the top of the `<style>` block (`--phosphor` is the green, `--amber` is the highlight, `--neg` is the red). |
| Pen width | The line `ctx.lineWidth = 22;` in the drawing-canvas section. |
| Canvas size | The `width` and `height` attributes of `<canvas id="drawCanvas">`. The drawing code scales to the canvas size. |
| Ink threshold | The `img[idx] > 25` check inside `preprocess()`. |
| Page text | The `<header>` and `<footer>` elements. |

The trained weights are the very large `const NET = {...}` line at the start of the `<script>` block. Next to the weights it stores the lists of strongest connections (`topIn` and `topOut`) that the network view draws, so swapping in a different model means regenerating those lists too.

## Limitations

- **Small model:** a 2-layer perceptron reaches 97.6% on MNIST, below what a convolutional network achieves. It can misread sloppy, thin or off-center digits.
- **Confidence is not certainty:** softmax can report 99% for a scribble that is not a digit at all. A high percentage means the network is sure *among these ten digits*, not that the drawing is a good digit.
- **MNIST style:** it was trained on MNIST-style digits, so unusual shapes (a crossed 7, a serifed 1, a very slanted 4) may confuse it.
- **One digit at a time:** it classifies the whole canvas as a single digit. Several digits are read as one.
- **Simplified network view:** it draws only the strongest connections and does not animate signals moving through the layers.
- **No eraser or brush size:** there is one pen width and a **Clear** button.
- **Training code not included:** the trained weights are embedded in `index.html`, but the script that trained them is not in this repository.
- **Testing status:** checked in Chromium by scripting mouse strokes for the digits 0, 1, 3, 7 and 8, which were all read correctly. Firefox, Safari and real touch screens have not been tested yet, so please open an issue if something misbehaves.

## Troubleshooting

| Problem | What to try |
| --- | --- |
| I only see code on GitHub | GitHub shows the source of `index.html`. Download the repository and open the file in a browser, or serve it with `python -m http.server`. |
| Nothing happens when I draw | Make sure JavaScript is enabled and that you opened `index.html` itself. The result says "waiting for input" until the first stroke. |
| It reads my digit wrongly | Click **Clear**, draw one larger and clearer digit in a single smooth shape, and check that the green input grid looks like your digit. |
| It is very confident about a wrong answer | See **Confidence is not certainty** above. The percentage is not a measure of correctness. |
| The fonts look different | You are offline, or Google Fonts is blocked. The page falls back to system fonts and works the same. |
| The page does not fit my phone | Below about 860 px the layout switches to one column. Rotate the phone or zoom out if the network view looks small. |
| The tab icon did not change | Browsers cache favicons. Hard-refresh the page (Ctrl+F5, or Cmd+Shift+R on a Mac). |

## Ideas for later

- Add an eraser and an adjustable brush size
- Publish the training script so the weights can be reproduced
- Animate signals travelling through the layers
- Compare this network with a small convolutional one
- Show the top three predictions next to the bars
- Test on more browsers and touch devices

## Built by

Made by [@uzzielaslam05-maker](https://github.com/uzzielaslam05-maker) as a portfolio project.
