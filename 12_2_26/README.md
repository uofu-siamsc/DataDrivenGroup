## Goal of today:
- See learning from data as an optimization problem: choose a model with adjustable parameters, measure the error (the loss), and find the parameters that make it small
- Solve (regularized) least squares in closed form, and see how regularization prevents overfitting
- Meet gradient descent through logistic regression, and see where activation functions come from
- Understand what a neural network is and what backpropagation computes, and train networks with PyTorch
- See them in action: approximate a function of one variable, and recognize handwritten digits (MNIST)
- Leave with a toolbox of NumPy and PyTorch commands for fitting your own models

**Reading:** Chapter 4 (Regression and Model Selection) and Chapter 6 (Neural Networks and Deep Learning) of the book.

## Getting started
1. Open VS Code with the `DataDrivenGroup` folder, open a terminal (**Terminal → New Terminal**), and run:
   ```
   git pull
   ```
1. Open the `12_2_26` folder and make your own copy of `optimization_learning.ipynb` (right-click it, choose **Copy**, then right-click and choose **Paste**). Keep your copy in the `12_2_26` folder, so it can find the `DATA` folder.
1. Open your copy and select the same kernel as last time.
1. Run the cell under **Setup** that says `%pip install torch`. This installs **PyTorch**, the library we'll use to train neural networks. It's the only new package this time (NumPy and Matplotlib are already installed), and it's a big download, so please **do this before the session**. It takes a few minutes.
1. Run the next cell (the **Setup** cell with the imports). If it prints the NumPy and PyTorch version numbers, you're ready.

The MNIST digit images (about 11 MB) are downloaded automatically into `DATA/mnist` the first time you run the digits section, so you'll need an internet connection then.

## The notebook
We'll go through it together on the screen, and you're welcome to run the cells along with us. Sections marked *(optional)* are for reading at home. The notebook is long, so if we run out of time we'll pick up at Part 3 next time.
1. **Least squares and ridge regression:** fit a curve to noisy data
   - the normal equations, with the proof in a **Proof** dropdown (click to expand)
   - overfitting, and how ridge regression (penalizing large coefficients) fixes it, with a short look at it through the SVD from last time
   - how the regularization parameter changes the fit, from wiggly to smooth to (for a huge value) nearly zero, and how it is chosen with held-out validation data
1. **Logistic regression and gradient descent:** classify two clouds of points
   - the sigmoid, our first *activation function*
   - the cross-entropy loss and its gradient
   - gradient descent, and what happens with different step sizes
   - the same thing in PyTorch, with automatic differentiation
1. **Neural networks and backpropagation**
   - neurons, layers, and why the nonlinear activation is essential (a ring and two interleaved spirals that no straight line can separate, but a network can)
   - how ReLU neurons build any function out of straight pieces
   - backpropagation: the chain rule, worked on a tiny network and then checked against PyTorch
   - a **toolbox** with every command you need
1. **Applications**
   - approximating a function of one variable with a neural network (and what depth does)
   - MNIST: handwritten digits, where a small network reaches about 97% accuracy

## To explore on your own time
`network_playground.ipynb` lets you train your own neural networks and see what happens when you change them: the number of neurons and layers, the activation function, the learning rate, the amount of noise, and more. It has two worked examples (approximating a function of one variable, and classifying points in the plane), helper functions with a cheat sheet, side-by-side comparisons, and a list of things to try. It uses the same `torch` install as the main notebook.

## Troubleshooting
- **`ModuleNotFoundError: No module named 'torch'`:** the install cell didn't finish, or it ran in a different Python than your kernel. Check the kernel name in the top right, run the `%pip install torch` cell again, and click **Restart** at the top of the notebook.
- **`pip` can't find a version of `torch`:** very new Python versions are sometimes not supported yet. Ask one of us. Alternatively, upload the notebook to [Google Colab](https://colab.research.google.com/), where PyTorch is already installed and nothing needs to be installed.
- **The MNIST download fails:** check your internet connection and run the cell again. If it keeps failing, ask one of us for the files.
- **Training the digit classifier takes forever:** your computer may be slow. Set `N_TRAIN = 10000` at the top of the cell that prepares the data, and run it and the cells below it again.
- **`FileNotFoundError` mentioning `../DATA`, or the notebook can't create `mnist`:** your notebook isn't in the `12_2_26` folder. Move your copy into `12_2_26`.
- Still stuck? Ask one of us!
