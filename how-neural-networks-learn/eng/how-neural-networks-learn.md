# How Neural Networks Learn: From Brain Cells to Artificial Neurons

<br><br>

>[!IMPORTANT]
>
> **The central idea:** signals are received, weighted, combined, and transformed into an output. During training, a neural network updates its weights so that its predictions become more accurate.

<br>


Artificial intelligence draws inspiration from the way biological neurons process information. Although a computer model is not a living brain cell, both systems can be described through a useful shared idea: receiving signals, combining information, and producing an output.

<br><br>

## 1. [How a biological neuron works]()

A biological neuron receives information through structures called **dendrites**. These branches collect signals from other neurons and carry them toward the cell body, where incoming activity is integrated.


When the combined input is strong enough to reach a threshold, the neuron generates a brief electrical event known as an **action potential**, or *spike*.

In a simplified description, the neuron's voltage rises beyond a threshold of approximately **−55 mV** and then returns toward its resting level, around **−70 mV**. The electrical impulse travels along the **axon**, which carries the signal away from the cell body. A **myelin sheath** surrounding parts of the axon helps the impulse travel more quickly. At the axon terminals, the signal is passed on to other cells.

<br><br>

## 2. [How an artificial neuron processes information]()

An artificial neuron follows a comparable computational pattern.

It receives a set of input values. Each input is multiplied by a **weight**, representing how strongly that input contributes to the calculation. Positive weights increase the combined value; negative weights reduce it.

The neuron adds these weighted inputs together and includes a **bias**, which shifts the value at which activation occurs. The result is then passed through an **activation function**, which determines the neuron's output.


In simplified mathematical form:

<br>

*This sentence marks a centered formula:*

$$
z = \sum_{i=1}^{n} w_i x_i + b
$$

$$
y = f(z)
$$

<br>

> *This sentence contains inline formulas:* here, $x_i$ represents an input, $w_i$ its weight, $b$ the bias, and $f$ the activation function.


<br>

## 3. [Biological and artificial neurons compared]()

<br>

| Biological system | Artificial neural network |
|---|---|
| Dendrites collect incoming signals | Input values are received |
| Synaptic connections vary in strength | Weights determine each input's influence |
| The cell body integrates incoming activity | Weighted inputs are summed and combined with a bias |
| A threshold helps trigger an action potential | An activation function transforms the summed value |
| The axon carries the impulse onward | The output is passed to another neuron or layer |


<br><br>


## 4. [Learning through connections and scale]()

The human brain contains on the order of **100 billion neurons**, interacting through an immense network of connections.

Artificial neural networks use many computational units to perform mathematical operations repeatedly. Modern systems can execute large numbers of these operations on graphics processing units (**GPUs**).

Learning takes place when the network's weights are adjusted during training. The model compares its outputs with the desired results and updates its parameters so that its performance improves. This process is often compared with the way biological connections can become stronger or weaker, although the mechanisms in brains and machine-learning systems are not the same.

The more useful the adjustments, the better the network becomes at mapping inputs to the outputs it is being trained to produce.

> **A remarkable idea:** one of today's most powerful technologies takes inspiration from one of nature's oldest information-processing systems: the human brain.


<br><br>


## 5. [Illustration: A signal moving through an artificial neuron]()

The illustration below is a simplified representation of an artificial neuron. Input signals are weighted, combined with a bias, passed through an activation function, and transformed into an output.

<br><br>

![Artificial neuron: input signals, weighted processing and output](artificial-neuron.svg)


