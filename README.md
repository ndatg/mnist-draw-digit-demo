# Draw a digit — a from-scratch MNIST network in the browser

A one-page demo: draw a digit with the mouse or a finger, and a neural
network names it while you draw. Below, the whole network is drawn with every
neuron shaded by its activation and the strongest paths of the signal. The network was written by hand in plain numpy
while working through Michael Nielsen's
[*Neural Networks and Deep Learning*](http://neuralnetworksanddeeplearning.com),
trained on MNIST, and saved with `Network.save`. The page loads that file and
runs the forward pass in JavaScript, with no libraries and no server-side code.

**Live demo:** <https://ndatg.github.io/mnist-draw-digit-demo/>

**Network:** `[784, 100, 10]`, sigmoid neurons, cross-entropy cost,
L2 regularization (λ = 5), **97.88%** on the 10,000 MNIST test images.

The training code is in
[numpy-mnist-from-scratch](https://github.com/ndatg/numpy-mnist-from-scratch).

## How it works

1. **Drawing.** A 280×280 canvas, black pen on white.
2. **Preprocessing, the way MNIST was made.** The drawing is cropped to the
   ink, scaled so that its longer side is 20 pixels (each small pixel is the
   average of the big ones that fall into it), and placed in a 28×28 field
   with its centre of mass in the middle. MNIST digits are white on black, so
   the drawing is inverted. Without this step the network sees a digit of the
   wrong size in the wrong place and guesses poorly.
3. **Forward pass.** The same feedforward as `network2.py`: for every layer
   $a' = \sigma(w a + b)$.
4. **Output.** The ten output neurons are drawn as circles, the darker the
   closer the activation is to 1, with the values beside them. The answer is
   the neuron with the largest activation. The outputs are ten separate
   sigmoids, so they do not add up to 1 and are not probabilities.

The page also shows the 28×28 image the network actually receives, which
makes it easy to see when preprocessing, not the network, is the problem.

## Inside the network

Under the drawing the whole network is drawn: the 784 input pixels as a
28×28 grid, the 100 hidden neurons and the 10 output neurons, each shaded by
its activation. A line is one term $w \cdot a$ of the next neuron's
$z = \sum w \cdot a + b$. Blue lines push the next neuron up, orange lines push
it down, and the larger $|w \cdot a|$, the thicker and darker the line. Of the
78,400 input→hidden paths only the strongest 400 are drawn.

- With no neuron selected, the paths into the answer are bright.
- Pointing at a hidden neuron shows its paths and its 784 incoming weights as
  a 28×28 picture: the shape of ink that turns it on.
- Pointing at an output neuron shows the votes of all hidden neurons for and
  against that digit, and the input paths of its strongest voters.

## Layout

| File | Contents |
|---|---|
| `index.html` | the page: drawing, preprocessing, forward pass, output and the network diagram, all in one file |
| `network-784-100-10-l2.json` | the trained network, exactly as `Network.save` in `network2.py` writes it: `sizes`, `weights`, `biases`, `cost` |
| `fonts/` | Computer Modern Unicode (CMU Serif, CMU Typewriter Text), the default LaTeX font, with its license `OFL.txt` |

Network file format:

| Key | Shape | Meaning |
|---|---|---|
| `sizes` | `[784, 100, 10]` | neurons in each layer |
| `weights` | layer → neuron → input | `weights[l][j][k]`: from neuron `k` of layer `l` to neuron `j` of layer `l + 1` |
| `biases` | layer → neuron → `[b]` | one column per layer, as numpy stores it |
| `cost` | string | `CrossEntropyCost` |

## License

MIT, see [LICENSE](LICENSE).

## References

- Michael A. Nielsen, *Neural Networks and Deep Learning*, Determination Press, 2015.
- MNIST (LeCun, Cortes, Burges), in the format from the
  [book's repository](https://github.com/mnielsen/neural-networks-and-deep-learning).
