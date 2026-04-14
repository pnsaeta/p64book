# Formatting in Matplotlib

## Cheat sheets

  - [Beginners](https://matplotlib.org/cheatsheets/handout-beginner.pdf)
  - [Intermediate users](https://matplotlib.org/cheatsheets/handout-intermediate.pdf)
  - [Tips and tricks](https://matplotlib.org/cheatsheets/handout-intermediate.pdf)
  - [Full sheet](https://matplotlib.org/cheatsheets/cheatsheets.pdf)

## Figures

You can override the default figure size by including the figsize keyword
argument:

~~~~ python
fig = plt.figure(figsize=(8,6)) # create a figure that is 8" x 6"
~~~~
To make all figures in a notebook use a different size, you can execute the
following code near the top of the notebook:

~~~~ python
import matplotlib as mpl
mpl.rcParams['figure.figsize'] = (8.0, 6.0)
~~~~
Or you can put your preference in your matplotlibrc so that it is loaded
automatically every time you use matplotlib. See [Configuration](./SW-Installation.md) for details.

## Subplots

A figure can have more than one set of *Axes*. There are several ways to create
these. The simplest is `plt.subplots()`, which creates a new figure and populates
it with the number of rows and columns of subplots that you specify.

~~~~ python
fig, axes = plt.subplots(1, 2, figsize=(8,5))
axleft, axright = axes  # if there is only one row, axes is a vector; otherwise, a 2-D array
axleft.plot(np.random.random(20), np.random.random(20), 'ro')
axright.plot(np.random.random(15), np.random.random(15), 'bs', markersize=12)
~~~~

If you wish to tie certain axes of the subplots to one another, pass
`sharex=True` and/or `sharey=True` as optional keyword arguments to
`plt.subplots()`. In [Figure %s](#subplots) the value of `sharey` was implicitly set to
`False`.

:::{figure} figs/subplots.webp
:width: 500px
:label: subplots

A simple figure with two subplots
:::

A pandas `DataFrame`.
:::

See [Pandas](./SW-pandas.md) for more information on how to use pandas.
