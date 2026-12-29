# MANTIS Neural Network for Arduino
(This readme prepared by Copilot)

MANTIS is a small C++ feed-forward neural-network library for Arduino boards and
other AVR or embedded systems with limited memory. It provides layer setup,
forward propagation, backpropagation training, configurable activation and loss
functions, and basic network diagnostics.

The library is intended for small, on-device experiments and datasets that fit in
the board's SRAM. It uses `double` values and dynamically allocates the network
and layer arrays, so memory use should be checked on the target board before
deploying a larger network.

## Features

- Feed-forward networks with configurable input, hidden, and output layers
- Backpropagation training
- Sigmoid, tanh, Identity, ReLU, Softplus, Leaky ReLU, and ELU activations
- MSE and binary cross-entropy loss functions
- Static and dynamic dataset training APIs
- Optional hidden-layer normalization and gradient clipping
- Bias nodes and bias weights
- Runtime activation, weight, delta, and network inspection
- Memory usage estimation helpers
- Serial reporting for training progress and network state

## Repository layout

```text
Library/
  Mantis_NN.h  NN public API and compile-time configuration
  Mantis_NN.cpp  NN implementation
```

## Installation

1. Install or open the Arduino IDE.
2. Copy `Mantis_NN.h` and `Mantis_NN.cpp` into an Arduino library folder named
   `Mantis_NN`, for example:

   ```text
   Arduino/libraries/Mantis_NN/Mantis_NN.h
   Arduino/libraries/Mantis_NN/Mantis_NN.cpp
   ```

3. Include the library in a sketch:

   ```cpp
   #include <Mantis_NN.h>
   ```

4. Compile for the selected board. Because the repository does not include
   `library.properties`, Arduino IDE Library Manager installation is not
   currently available; copy the two source files manually.

## Quick start: XOR

The following sketch creates a 2-input, 3-node hidden, 1-output network, trains
it on XOR data, and prints the four predictions.

```cpp
#include <Mantis_NN.h>

NN network;

void setup() {
  Serial.begin(9600);

  network.setNumOfLayers(3);
  network.setNumOfNodes(0, 2); // input layer
  network.setNumOfNodes(1, 3); // hidden layer
  network.setNumOfNodes(2, 1); // output layer

  network.initEmptyNN();
  network.randomizeWeights(0);

  double inputs[4][2] = {
    {0.0, 0.0},
    {0.0, 1.0},
    {1.0, 0.0},
    {1.0, 1.0}
  };
  double targets[4][1] = {
    {0.0},
    {1.0},
    {1.0},
    {0.0}
  };

  double finalLoss =
    network.list_train_static_data(inputs, targets, 4);

  Serial.print("Final loss: ");
  Serial.println(finalLoss);

  for (byte row = 0; row < 4; row++) {
    network.propagate_network(inputs[row]);
    Serial.print(inputs[row][0]);
    Serial.print(", ");
    Serial.print(inputs[row][1]);
    Serial.print(" -> ");
    Serial.println(network.getOut(0), 6);
  }
}

void loop() {
}
```

For this default configuration, keep training and target values in the
`0.0` to `1.0` range. `NN_REPORT_MODE` prints training progress through
`Serial`.

## Building a network

Use the following sequence:

```cpp
NN network;

network.setNumOfLayers(3);
network.setNumOfNodes(0, 4); // input nodes
network.setNumOfNodes(1, 8); // hidden nodes
network.setNumOfNodes(2, 2); // output nodes

network.initEmptyNN();
network.randomizeWeights(seed);
```

Layer index `0` is the input layer, and the last index is the output layer.
Weights are initialized to a random value in
`[-NN_WEIGHTS_INIT_COEF, NN_WEIGHTS_INIT_COEF]`. Bias weights use the same
range.

For repeated runs, use the same seed to reproduce the initial weights.

## Training

### Static 2D arrays

Use `list_train_static_data()` when the complete training set is available as
stack or static arrays:

```cpp
double X[3][2] = {{0.0, 0.0}, {0.5, 0.5}, {1.0, 1.0}};
double Y[3][1] = {{0.0}, {0.5}, {1.0}};

double loss = network.list_train_static_data(X, Y, 3);
```

The third argument is the number of records in the data set. The number of input
and target columns must match the input and output layer node counts.

### Dynamic 2D arrays

Use `list_train_dynamic_data()` when rows are held in dynamically allocated
arrays:

```cpp
double** X;
double** Y;

// Allocate and fill X and Y before training.
double loss = network.list_train_dynamic_data(X, Y, rowCount);
```

### One-record training

For incremental or streamed training:

```cpp
double input[2] = {0.0, 1.0};
double target[1] = {1.0};

double loss = network.single_train(input, target);
```

Training repeats according to `NN_EPOCHS_CNT`,
`NN_TRAINING_CYCLES_CNT`, and `NN_MAX_LOSS`. It stops early once the average
loss reaches `NN_MAX_LOSS`.

## Running inference

After training, or after manually loading weights, scale an input row to the
configured activation domain and pass it to the network:

```cpp
double input[2] = {0.0, 1.0};
network.propagate_network(input);

double prediction = network.getOut(0);
```

Use `getOut()` for output-layer values or `disp_Outputs()` to print them.
For non-binary output values, call `descale_output()` or
`calc_output_inv_activation_and_descale()` with the original target range.

## Data scaling

Neural-network inputs and targets should be scaled consistently. The library
includes mapping helpers:

```cpp
double scaledInput = network.fun_map(
  rawInput, rawMinimum, rawMaximum,
  network.getHLDomMin(), network.getHLDomMax()
);

double scaledTarget = network.scale_to_output_domain(
  rawTarget, rawTargetMinimum, rawTargetMaximum
);
```

For example, if raw input values are from `-10.0` to `10.0`, map them to
`0.0` to `1.0` for the default sigmoid configuration. Always apply the same
minimum and maximum to training and inference inputs.

## Compile-time configuration

Configuration is in `Library/Mantis_NN.h`. Choose exactly one setting in each
section.

### Activation functions

Hidden and output activations are selected independently:

```cpp
#define NN_HL_AFUN_SIGMOID
#define NN_OL_AFUN_SIGMOID
```

Available hidden/output settings:

- `NN_HL_AFUN_SIGMOID` / `NN_OL_AFUN_SIGMOID`
- `NN_HL_AFUN_TANH` / `NN_OL_AFUN_TANH`
- `NN_HL_AFUN_ID` / `NN_OL_AFUN_ID`
- `NN_HL_AFUN_RELU` / `NN_OL_AFUN_RELU`
- `NN_HL_AFUN_SOFTPLUS` / `NN_OL_AFUN_SOFTPLUS`
- `NN_HL_AFUN_LEAKYRELU` / `NN_OL_AFUN_LEAKYRELU`
- `NN_HL_AFUN_ELU` / `NN_OL_AFUN_ELU`

Comment out the active setting and enable one alternative. Keep the hidden and
output selections consistent with the problem and target range.

### Loss functions

- `NN_LOSSFUN_MSE`: mean squared error
- `NN_LOSSFUN_BCE`: binary cross entropy

Enable one loss setting. MSE is the default.

### Training and diagnostics

Common settings include:

| Setting | Default | Purpose |
| --- | --- | --- |
| `NN_TRAINING_SPEED` | `0.1` | Weight update speed |
| `NN_EPOCHS_CNT` | `200` | Maximum training epochs |
| `NN_TRAINING_CYCLES_CNT` | `1` | Training passes per record per epoch |
| `NN_MAX_LOSS` | `0.0025` | Early-stop loss threshold |
| `NN_WEIGHTS_INIT_COEF` | `1.0` | Initial weight range |
| `NN_BIAS_INIT_VAL` | `1.0` | Initial bias-node value |
| `NN_REPORT_MODE` | enabled | Serial training reports |
| `NN_DEBUG_MODE` | disabled | Detailed Serial diagnostics |

Optional settings include:

- `NN_HL_NORMALISATION`: normalize hidden-layer weighted sums
- `NN_USE_GRADIENT_CLIPPING`: enable the configured clipping coefficient
- `NN_HL_DOM_MIN` / `NN_HL_DOM_MAX`: hidden activation domain
- `NN_OL_DOM_MIN` / `NN_OL_DOM_MAX`: output activation domain
- `NN_LEAKY_RELU_COEFF`: coefficient for Leaky ReLU and ELU
- `NN_GRADIENT_CLIPPING_COEF`: clipping coefficient

Change configuration before compiling. Recompile the sketch and library after
changing activation, loss, or domain settings.

## Inspecting and debugging the network

```cpp
network.disp_NN();
network.disp_layer(1);
network.disp_Outputs();

byte layerCount = network.getCntL();
byte outputCount = network.getCntN(network.getCntL() - 1);
double weight = network.getW(layerIndex, nodeIndex, weightIndex);
```

Available setters let you inspect or manually initialize individual activations,
biases, bias weights, deltas, and input weights.

Enable `NN_REPORT_MODE` for loss and training summaries. Enable `NN_DEBUG_MODE`
only while debugging, because it produces substantially more serial output.
Call `Serial.begin()` before training or propagation when serial reporting is
enabled.

## Memory

MANTIS uses dynamic allocation for:

- the layer array
- node activation, bias, delta, and bias-weight arrays
- input-weight arrays

The network can be small enough for boards such as the Arduino Nano, but larger
datasets and wide hidden layers can quickly exhaust SRAM. Use this before
initialization to estimate the network:

```cpp
Serial.print("Estimated total layer RAM: ");
Serial.println(network.estimateTotalLayersRAM());
```

After initialization, `estimateHiddenLayerRAM()` and
`estimateInputLayerRAM()` can estimate additional layers. Board-specific free
RAM should be checked with the target board's normal memory utilities.

## API overview

### NN setup

- `setNumOfLayers(byte)`
- `setNumOfNodes(byte layer, byte nodes)`
- `initEmptyNN()`
- `randomizeWeights(byte seed)`

### Training

- `single_train(double* input, double* target)`
- `list_train_dynamic_data(double** inputs, double** targets, byte rows)`
- `list_train_static_data(double (&inputs)[R][I], double (&targets)[R][O], byte rows)`

### Inference

- `propagate_network(double* input)`
- `getOut(byte node)`
- `disp_Outputs()`

### Scaling

- `fun_map(value, inputMin, inputMax, outputMin, outputMax)`
- `scale_to_hidden_domain(...)`
- `scale_to_output_domain(...)`
- `descale_output(outputIndex, targetMin, targetMax)`
- `calc_output_inv_activation_and_descale(outputIndex, targetMin, targetMax)`

### Inspection

- `getCntL()`, `getCntN()`, `getCntW()`
- `getA()`, `getB()`, `getD()`, `getWb()`, `getW()`
- `setA()`, `setB()`, `setD()`, `setWb()`, `setW()`
- `disp_NN()`, `disp_layer()`

## Limitations

- Uses `double` values and dynamic memory
- Intended for small datasets and networks
- No built-in model serialization API
- No built-in `library.properties` Arduino package metadata
- Momentum and copy/move constructors are not implemented
- Dynamic datasets must remain allocated for the lifetime of training
- No cross-validation or dataset-shuffling implementation

## License

See [LICENSE](LICENSE) for the repository license.
