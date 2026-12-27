# Quant Lab

[Open the interactive workbook](https://gyoct.github.io/quant-lab/)

Explore how market features become forecasts using synthetic observations. All calculations run in your browser.

## Try it

1. Select a hidden neuron and change its order flow weight. Compare the weighted sum with its activation.
2. Take one gradient step and inspect the loss. Reset and compare tanh with ReLU.
3. Fit a regression, toggle the return shock and refit. Explain why the slope changes.
4. Compare the CNN window and recurrent state, then practice the interview cards.

## Development

Open `index.html` directly or run `python3 -m http.server 8000` from the repository root. No dependencies or build step are required. Progress resets on reload.

Before publishing a change, check neuron selection, reset and undo, regression fit, sequence controls and the answer deck on desktop and mobile.

## Ideas for future sessions

- Visualize regularization paths on correlated signals
- Animate forward and backward passes
- Compare GRU gates with fixed exponential smoothing
- Explore attention masks and walk-forward validation
