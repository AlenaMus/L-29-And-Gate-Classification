# AND Gate Classification Exercise

## Overview
This exercise demonstrates the implementation of a perceptron algorithm to learn the AND gate logical function. The perceptron is a fundamental building block of neural networks, capable of learning linearly separable binary classification problems.

## Problem Description

### AND Gate Truth Table
The AND gate is a logical operation with two inputs that produces an output of 1 only when both inputs are 1.

| X₀ | X₁ | X₂ | Y |
|----|----|----|---|
| 1  | 0  | 0  | 0 |
| 1  | 0  | 1  | 0 |
| 1  | 1  | 0  | 0 |
| 1  | 1  | 1  | 1 |

Note: X₀ is the bias term (always 1), X₁ and X₂ are the actual inputs.

## Neural Network Architecture

The perceptron for AND gate classification consists of a single neuron with three inputs.

**Training Summary:**
- **Total Iterations**: 33 iterations to convergence
- **Initial Weights**: W = [-0.1, 3, -2]
- **Final Weights**: W = [-2.1, 2, 1]

**Network Flow:**
1. **Input Layer**: Three inputs (X₀, X₁, X₂) where X₀ is always 1 (bias term)
2. **Weighted Sum**: z = W₀·X₀ + W₁·X₁ + W₂·X₂
3. **Activation Function**: ŷ = sign(z) where:
   - sign(z) = 1 if z > 0
   - sign(z) = 0 if z ≤ 0
4. **Output**: Binary classification result (0 or 1)

### Visual Representation

```
    ┌─────────┐
    │ X₀ = 1  │──W₀──┐
    └─────────┘      │
                     │    ┌───────┐      ┌──────────┐      ┌────────┐
    ┌─────────┐      ├───▶│   Σ   │─────▶│  sign()  │─────▶│   ŷ    │
    │   X₁    │──W₁──┤    └───────┘      └──────────┘      └────────┘
    └─────────┘      │     Weighted        Activation        Output
                     │      Sum            Function
    ┌─────────┐      │
    │   X₂    │──W₂──┘
    └─────────┘

    Inputs           Weights    Processing         Result
```

## Algorithm Details

### Perceptron Model
- **Model**: Single-layer perceptron with sign activation function
- **Output Formula**: `Output = W^T · X = sign(W₀·X₀ + W₁·X₁ + W₂·X₂)`
- **Initial Weights**: W = [-0.1, 3, -2]

### Training Configuration
- **Batch Size**: 1 sample (online learning)
- **Epochs**: 4 complete passes through the dataset
- **Learning Method**: Perceptron learning rule

### Weight Update Rule
The perceptron updates weights when a misclassification occurs:
- **For False Positives** (predicted 1, actual 0): `W_new = W_old - X`
- **For False Negatives** (predicted 0, actual 1): `W_new = W_old + X`

## Training Process

The PDF document shows 33 iterations of the perceptron learning algorithm, demonstrating:

1. **Forward Pass**: Calculate `W^T · X` for each training example
2. **Classification**: Apply sign function (if result > 0, predict 1; otherwise predict 0)
3. **Weight Update**: Adjust weights when prediction is incorrect
4. **Convergence**: Continue until all training examples are correctly classified

### Final Solution
After training, the final weight vector learned is:
```
W = [-2.1, 2, 1]
```

Final decision function:
```
f(x) = -2.1·X₀ + 2·X₁ + 1·X₂
```

This function correctly classifies all AND gate inputs by separating the positive class (1,1) → 1 from the negative classes.

## Key Concepts Demonstrated

1. **Binary Classification**: The AND gate is a binary classification problem
2. **Linear Separability**: The AND gate is linearly separable, making it solvable by a perceptron
3. **Iterative Learning**: Weights are updated iteratively based on errors
4. **Convergence**: The perceptron algorithm converges for linearly separable problems
5. **Bias Term**: X₀ = 1 acts as a bias, allowing the decision boundary to shift

## Implementation Goals

When implementing this exercise in code, you should:

1. Initialize the perceptron with the given starting weights
2. Implement the forward pass (dot product + sign activation)
3. Implement the perceptron learning rule for weight updates
4. Train for multiple epochs until convergence
5. Verify that the final model correctly classifies all 4 input combinations
6. Optionally visualize the decision boundary in 2D space (X₁, X₂)

## Educational Value

This exercise helps understand:
- How neural networks learn from data through iterative weight updates
- The mathematical foundations of perceptron learning
- Why certain logical functions (like AND, OR) are easy for perceptrons while others (like XOR) are not
- The concept of linear separability in machine learning
