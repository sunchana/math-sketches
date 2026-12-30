# Math sketches

Three interactive sketches that turn queueing theory and complex functions into images you can play with. They run in the browser, with nothing to install.

**[Open the sketches](https://sunchana.github.io/math-sketches/)**

<a href="https://sunchana.github.io/math-sketches/policy-map.html"><img src="https://sunchana.github.io/math-sketches/thumbs/policy-map.jpg" width="400" alt="Policy map"></a>

**[Policy map](https://sunchana.github.io/math-sketches/policy-map.html)** (`policy-map.html`): two checkout lines and one new customer. Every point is a state of the queues, shaded by which line the customer should join. Change how much waiting hurts and the border bends.

<a href="https://sunchana.github.io/math-sketches/lambert-w.html"><img src="https://sunchana.github.io/math-sketches/thumbs/lambert-w.jpg" width="400" alt="Lambert W, painted"></a>

**[Lambert W, painted](https://sunchana.github.io/math-sketches/lambert-w.html)** (`lambert-w.html`): the Lambert W function spread over the complex plane, branch by branch. A red point slides along as the queue gets busier.

<a href="https://sunchana.github.io/math-sketches/taylor-break.html"><img src="https://sunchana.github.io/math-sketches/thumbs/taylor-break.jpg" width="400" alt="Where the series breaks"></a>

**[Where the series breaks](https://sunchana.github.io/math-sketches/taylor-break.html)** (`taylor-break.html`): a Taylor series built one term at a time. Inside the red circle it settles on the true answer. Outside, every new term makes it wilder.

To run them on your own computer, download the files and open `index.html`. They use WebGL, which current browsers include.

## Source

After Olivier Bilenne 2021, "Dispatching to Parallel Servers: Solutions of Poisson's Equation for First-Policy Improvement", [Queueing Systems 99, 199–230](https://doi.org/10.1007/s11134-021-09713-y). Free to read at [arXiv:1803.10688](https://arxiv.org/abs/1803.10688).

Policy map uses an approximation for every waiting cost except the linear one. The paper derives the exact values. The notes in each sketch say which part of the paper it comes from.

Made with Claude.
