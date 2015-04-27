Neural Network
=======================

Introduction 
------------

Implementation
--------------

The present implementation can be broken down into the following components.

* Layer
* Connections
* Activation Functions
* Init Rules
* Optimizer

The components and their implementation is further discussed.

### Layer

### Connections

A connection links two layer. To be exact it links the output of the first layer to the input of the second layer. The connection has the ability to transform the information on the way to the second layer, e.g. by connecting only the diagonal elements or by multiplying with a constant factor. In addition, the connection also transmits the calculated errors backwards to the first layer.

```
FullConnection<> connection(inputLayer, hiddenLayer, steepestDescentOptimizer);
```

### Activation functions

**LogisticFunction**

Applies the logistic function element-wise to the input, thus outputting a tensor of the same dimension.

The logistic function is defined as:

```
* f(x) = \frac{1}{1 + e^{-x}}
* f'(x) = f(x) * (1 - f(x))
* f^{-1}(y) = ln(\frac{y}{1-y})
```

**IdentityFunction**

Applies the identity function element-wise to the input, thus outputting a tensor of the same dimension.

The logistic function is defined as:

```
 * f(x) = x
 * f'(x) = 1
```

**RectifierFunction**

Applies the rectified linear unit (ReLU) function element-wise to the input, thus outputting a tensor of the same dimension.

The rectified linear unit function is defined as:

```
 * f(x) = \max(0, x)
 * f'(x) = \left\{
 *   \begin{array}{lr}
 *     1 & : x > 0 \\
 *     0 & : x \le 0
 *   \end{array}
 * \right
```

**SoftsignFunction**

Applies the softsign function element-wise to the input, thus outputting a tensor of the same dimension.

The softsign function is defined as:

```
 * f(x) = \frac{x}{1 + \abs{x}}
 * f'(x) = (1 - \abs{x})^2
 * f(x) = \left\{
 *   \begin{array}{lr}
 *     -\frac{y}{y-1} & : x > 0 \\
 *     \frac{x}{1 + x} & : x \le 0
 *   \end{array}
 * \right
```

**TanhFunction**

Applies the Tangens Hyperbolic function element-wise to the input, thus outputting a tensor of the same dimension.

The Tangens Hyperbolic function is defined as:

```
 * f(x) &=& \frac{e^x - e^{-x}{e^x + e^{-x}}}
 * f'(x) &=& 1 - tanh^2(x)
 * f^{-1}(x) &=& atan(x)
```

### Init Rules

### Optimizer