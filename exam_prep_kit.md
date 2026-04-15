# 🚀 NIGHT BEFORE EXAM SURVIVAL KIT
## 23AD601 — Optimization Techniques in Machine Learning
### Sri Krishna College of Engineering and Technology | B.Tech AI & DS | Batch 2023–2027

> ⚡ **Exam Ready. Exam Smart. Score Maximum.**

---

# 📚 TABLE OF CONTENTS
1. [Module 1 — Introduction to Optimization in ML](#module-1)
2. [Module 2 — Convex and Non-Convex Optimization](#module-2)
3. [Module 3 — Advanced Optimization Techniques](#module-3)
4. [Top Extra Important Questions](#extra-important)
5. [2-Mark Q&A (Minimum 10)](#2-mark)
6. [Last Day Revision Notes](#revision)

---

# MODULE 1: INTRODUCTION TO OPTIMIZATION IN MACHINE LEARNING {#module-1}

## ⭐ IMPORTANT 16-MARK QUESTIONS

---

### Q1. Explain Gradient Descent and its variants in detail. Compare Batch, Stochastic, and Mini-Batch Gradient Descent. (16 Marks)

#### **Definition**
**Gradient Descent** is a first-order iterative optimization algorithm used to minimize a loss function by iteratively moving in the direction of the steepest descent (negative gradient).

#### **Core Concept**
The update rule for Gradient Descent is:

```
θ = θ - α · ∇J(θ)
```

Where:
- `θ` = model parameters (weights)
- `α` = learning rate (step size)
- `∇J(θ)` = gradient of the loss function with respect to θ

---

#### **Variant 1: Batch Gradient Descent (BGD)**

**Definition:** Uses the entire training dataset to compute the gradient in each step.

**Update Rule:**
```
θ = θ - α · (1/m) · Σ ∇J(θ; x(i), y(i))   [for all m samples]
```

**Algorithm Steps:**
1. Initialize θ randomly
2. For each epoch:
   - Compute gradient over ALL training samples
   - Update θ using above formula
3. Repeat until convergence

**Advantages:**
- Stable convergence
- Guaranteed to reach global minimum for convex functions
- Vectorizable and efficient on GPU

**Limitations:**
- Very slow for large datasets
- Requires entire dataset in memory
- Cannot be used for online learning

---

#### **Variant 2: Stochastic Gradient Descent (SGD)**

**Definition:** Updates parameters after each individual training sample.

**Update Rule:**
```
θ = θ - α · ∇J(θ; x(i), y(i))   [for ONE sample at a time]
```

**Algorithm Steps:**
1. Initialize θ randomly
2. Shuffle training data
3. For each sample (x(i), y(i)):
   - Compute gradient for that single sample
   - Update θ
4. Repeat for all epochs

**Advantages:**
- Fast updates; works well for online learning
- Can escape local minima due to noise
- Memory efficient

**Limitations:**
- High variance in updates → noisy convergence
- May overshoot the minimum
- Learning rate tuning is critical

---

#### **Variant 3: Mini-Batch Gradient Descent**

**Definition:** Computes gradient over a small batch (typically 32–256 samples).

**Update Rule:**
```
θ = θ - α · (1/b) · Σ ∇J(θ; x(i), y(i))   [for batch size b]
```

**Algorithm Steps:**
1. Initialize θ randomly
2. Split data into mini-batches of size b
3. For each mini-batch:
   - Compute gradient
   - Update θ
4. Repeat for all epochs

**Advantages:**
- Balances speed and stability
- Allows vectorized computation
- Works well with GPUs

**Limitations:**
- Requires tuning of batch size
- More hyperparameters to manage

---

#### **Comparison Table**

| Feature | Batch GD | SGD | Mini-Batch GD |
|---|---|---|---|
| Data Used | Full dataset | 1 sample | b samples |
| Speed | Slow | Fast | Moderate |
| Convergence | Stable | Noisy | Moderately stable |
| Memory | High | Low | Medium |
| GPU Efficiency | Good | Poor | Best |
| Online Learning | No | Yes | Partially |

---

#### **Learning Rate Scheduling**

To improve convergence, learning rate is varied:

| Method | Formula |
|---|---|
| Step Decay | `α = α₀ × drop^(epoch/drop_every)` |
| Exponential Decay | `α = α₀ × e^(−kt)` |
| 1/t Decay | `α = α₀ / (1 + decay × t)` |

**Diagram:**
```
Loss
 |  \
 |   \       BGD
 |    \____/
 |     ~~~   SGD (noisy)
 |    ----   Mini-batch
 |________________________ Epochs
```

#### **Example (Python - SGD in PyTorch):**
```python
import torch.optim as optim
optimizer = optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
for epoch in range(100):
    for x_batch, y_batch in dataloader:
        optimizer.zero_grad()
        loss = criterion(model(x_batch), y_batch)
        loss.backward()
        optimizer.step()
```

#### **Conclusion:**
Mini-Batch Gradient Descent is the most widely used variant in practice as it provides a balance between the stability of Batch GD and the speed of SGD. Modern deep learning frameworks default to mini-batch updates.

---

### Q2. Describe the role of optimization in machine learning. Explain Python libraries used for optimization — SciPy, TensorFlow, and PyTorch. (16 Marks)

#### **Definition**
**Optimization in ML** refers to the process of minimizing (or maximizing) an objective function (loss function) by adjusting model parameters to achieve the best model performance.

#### **Role of Optimization in ML**

1. **Training Models:** Optimization drives the learning process — adjusting weights to reduce prediction error.
2. **Loss Minimization:** Objective is to find θ* such that: `θ* = argmin J(θ)`
3. **Generalization:** Regularization through optimization improves model generalization.
4. **Convergence Control:** Determines how fast and accurately the model learns.
5. **Hyperparameter Tuning:** Optimization is used to search for the best hyperparameters.

**Optimization Flow in ML:**
```
Data → Model → Predictions → Loss Function → Optimizer → Update Parameters → Repeat
```

---

#### **1. SciPy (scipy.optimize)**

**Definition:** SciPy is a Python library providing scientific computing tools including optimization routines.

**Key Functions:**

| Function | Purpose |
|---|---|
| `minimize()` | Minimize scalar function |
| `minimize_scalar()` | 1D minimization |
| `linprog()` | Linear programming |
| `curve_fit()` | Curve fitting |
| `differential_evolution()` | Global optimization |

**Supported Methods in minimize():**
- `'BFGS'` — Quasi-Newton method
- `'L-BFGS-B'` — Memory-efficient BFGS
- `'Nelder-Mead'` — Simplex method
- `'CG'` — Conjugate Gradient
- `'trust-ncg'` — Trust-region Newton CG

**Example:**
```python
from scipy.optimize import minimize
import numpy as np

def rosenbrock(x):
    return (1 - x[0])**2 + 100*(x[1] - x[0]**2)**2

result = minimize(rosenbrock, x0=[0, 0], method='BFGS')
print(result.x)  # Optimal parameters
```

**Advantages:**
- Wide range of algorithms
- Easy to use for research and testing
- Excellent documentation

---

#### **2. TensorFlow**

**Definition:** TensorFlow is an open-source deep learning framework by Google providing automatic differentiation and GPU-accelerated optimization.

**Key Optimizers in TensorFlow/Keras:**

| Optimizer | Class |
|---|---|
| SGD | `tf.keras.optimizers.SGD` |
| Adam | `tf.keras.optimizers.Adam` |
| RMSprop | `tf.keras.optimizers.RMSprop` |
| Adagrad | `tf.keras.optimizers.Adagrad` |

**Example:**
```python
import tensorflow as tf

model = tf.keras.Sequential([
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dense(1)
])
model.compile(optimizer=tf.keras.optimizers.Adam(lr=0.001),
              loss='mse')
model.fit(X_train, y_train, epochs=50, batch_size=32)
```

**Key Feature:** `GradientTape` for custom training loops:
```python
with tf.GradientTape() as tape:
    predictions = model(x)
    loss = loss_fn(y, predictions)
grads = tape.gradient(loss, model.trainable_variables)
optimizer.apply_gradients(zip(grads, model.trainable_variables))
```

---

#### **3. PyTorch**

**Definition:** PyTorch is an open-source ML framework by Meta (Facebook) with dynamic computation graphs and flexible optimization.

**Key Optimizers in PyTorch (torch.optim):**

| Optimizer | Class |
|---|---|
| SGD | `optim.SGD` |
| Adam | `optim.Adam` |
| RMSprop | `optim.RMSprop` |
| L-BFGS | `optim.LBFGS` |

**Example:**
```python
import torch
import torch.optim as optim

optimizer = optim.Adam(model.parameters(), lr=0.001)
for epoch in range(100):
    optimizer.zero_grad()
    output = model(x_train)
    loss = criterion(output, y_train)
    loss.backward()
    optimizer.step()
```

**Key Feature:** Dynamic computational graph (define-by-run).

---

#### **Comparison Table**

| Feature | SciPy | TensorFlow | PyTorch |
|---|---|---|---|
| Primary Use | Classical optimization | Production DL | Research DL |
| GPU Support | No | Yes | Yes |
| AutoGrad | No | Yes | Yes |
| Ease of Use | High | Medium | High |
| Scalability | Low | High | High |

#### **Conclusion:**
Each library serves different purposes. SciPy is ideal for classical optimization problems, TensorFlow for large-scale production deep learning, and PyTorch for flexible research-oriented deep learning. Together, they form a comprehensive ecosystem for ML optimization.

---

### Q3. Explain Convergence Analysis of Gradient Descent with Learning Rate Scheduling. (16 Marks)

#### **Definition**
**Convergence** in optimization means reaching a state where the loss function no longer decreases significantly, i.e., the algorithm has found an optimal or near-optimal solution.

**Convergence Condition:**
```
|J(θ(t+1)) - J(θ(t))| < ε   (for some small ε > 0)
```

---

#### **Factors Affecting Convergence**

1. **Learning Rate (α):** Most critical hyperparameter
   - Too large → overshooting, divergence
   - Too small → very slow convergence
   - Optimal → smooth convergence

2. **Gradient Magnitude:** Large gradients → large updates
3. **Loss Landscape:** Convex vs. non-convex determines ease of convergence
4. **Initialization:** Starting point affects convergence path

---

#### **Convergence Behavior Diagram**

```
Loss
 |
 |   α too large (diverge)  /\/\/
 |                        /
 |   α optimal          /
 |                   \_____
 |   α too small   \________
 |
 |______________________________ Iterations
```

---

#### **Learning Rate Scheduling Techniques**

**1. Step Decay:**
```
α(t) = α₀ × γ^⌊t/s⌋
```
- γ = decay factor (e.g., 0.5)
- s = step size (epochs)

**2. Exponential Decay:**
```
α(t) = α₀ × e^(−λt)
```

**3. Cosine Annealing:**
```
α(t) = α_min + 0.5(α_max - α_min)(1 + cos(πt/T))
```

**4. Warm Restarts:**
Restart the learning rate periodically to escape local minima.

**5. Cyclical Learning Rate (CLR):**
Oscillates between min and max learning rate in cycles.

---

#### **Convergence Guarantees**

| Scenario | Convergence |
|---|---|
| Convex + Fixed α | Guaranteed if α ≤ 1/L (L = Lipschitz constant) |
| Non-Convex + Fixed α | Converges to local minimum |
| SGD with decaying α | Converges if Σα = ∞ and Σα² < ∞ |

**Lipschitz Condition:**
```
|∇J(θ₁) - ∇J(θ₂)| ≤ L|θ₁ - θ₂|
```

---

#### **Python Implementation (Learning Rate Scheduler in TensorFlow):**
```python
import tensorflow as tf

lr_schedule = tf.keras.optimizers.schedules.ExponentialDecay(
    initial_learning_rate=0.01,
    decay_steps=1000,
    decay_rate=0.96
)
optimizer = tf.keras.optimizers.SGD(learning_rate=lr_schedule)
```

#### **Conclusion:**
Proper learning rate scheduling is crucial for fast and stable convergence. Adaptive methods like Adam automatically adjust learning rates per parameter, making them more robust than fixed learning rate approaches.

---

### Q4. Discuss the concept of Stochastic Gradient Descent (SGD) with momentum and explain its advantages over vanilla SGD. (16 Marks)

#### **Definition**
**SGD with Momentum** is an enhancement of standard SGD that accumulates a velocity vector in the direction of persistent gradient updates, enabling faster and smoother convergence.

**Core Idea:** Like a ball rolling down a hill — gains momentum in the consistent direction.

---

#### **Mathematical Formulation**

**Vanilla SGD:**
```
θ = θ - α · ∇J(θ)
```

**SGD with Momentum:**
```
v(t) = β · v(t-1) + α · ∇J(θ)
θ(t) = θ(t-1) - v(t)
```

Where:
- `v(t)` = velocity (momentum vector)
- `β` = momentum coefficient (typically 0.9)
- `α` = learning rate

---

#### **Nesterov Accelerated Gradient (NAG)**

An improvement: compute gradient at the "look-ahead" position:
```
v(t) = β · v(t-1) + α · ∇J(θ - β·v(t-1))
θ(t) = θ(t-1) - v(t)
```

**Advantage:** Corrects direction before taking the full step.

---

#### **Effect of Momentum Diagram**
```
Without Momentum:   zigzag path toward minimum
        /\/\/\/\/\
With Momentum:      smooth curved path
        ~~~~~~~~~~~> minimum
```

---

#### **Advantages of Momentum over Vanilla SGD**

| Feature | Vanilla SGD | SGD + Momentum |
|---|---|---|
| Convergence Speed | Slow | Fast |
| Oscillations | High | Reduced |
| Saddle Point Escape | Weak | Effective |
| Direction Consistency | No memory | Remembers direction |

---

#### **Python Implementation:**
```python
# PyTorch
optimizer = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)

# TensorFlow
optimizer = tf.keras.optimizers.SGD(learning_rate=0.01, momentum=0.9)
```

#### **Advantages:**
- Faster convergence
- Reduced oscillations
- Better escape from local minima

#### **Limitations:**
- Adds hyperparameter β
- Can overshoot in some cases

#### **Conclusion:**
SGD with Momentum significantly improves training efficiency and is widely used as the baseline optimizer before considering adaptive methods like Adam.

---

### Q5. Define and explain the Python libraries SciPy, TensorFlow, and PyTorch for optimization with code examples and compare their capabilities. (16 Marks)

*(Refer to Q2 above — this is covered comprehensively in Q2)*

---

# MODULE 2: CONVEX AND NON-CONVEX OPTIMIZATION {#module-2}

## ⭐ IMPORTANT 16-MARK QUESTIONS

---

### Q6. Explain Convex and Non-Convex optimization. Discuss first-order and second-order optimization methods. (16 Marks)

#### **Definition**
**Convex Optimization:** Optimization over a convex set where the objective function is convex — any local minimum is a global minimum.

**Formal Definition (Convex Function):**
```
f(λx + (1-λ)y) ≤ λf(x) + (1-λ)f(y)   for all x,y and λ ∈ [0,1]
```

**Non-Convex Optimization:** The objective function has multiple local minima, saddle points, and plateaus — common in deep learning.

---

#### **Visual Comparison**

```
Convex:                Non-Convex:
   \_/                   /\   /\
  Only 1               /  \_/  \
  minimum           Many local minima
```

---

#### **Key Differences**

| Feature | Convex | Non-Convex |
|---|---|---|
| Local = Global? | YES | NO |
| Difficulty | Easier | Harder |
| Guarantee | Global optimum | Local optimum only |
| Examples | SVM, Linear Reg | Neural Networks |

---

#### **First-Order Optimization Methods**

Use only gradient (first derivative) information.

**1. Gradient Descent:**
```
θ(t+1) = θ(t) - α · ∇f(θ)
```

**2. Conjugate Gradient Descent:**
- Uses conjugate directions instead of steepest descent
- Update rule:
```
d(k+1) = -∇f(x(k+1)) + β(k) · d(k)
β(k) = ||∇f(x(k+1))||² / ||∇f(x(k))||²   [Fletcher-Reeves]
```

**Advantages over GD:**
- Converges in at most n steps for n-dimensional quadratic functions
- No need to store Hessian

**3. Subgradient Method (for non-smooth functions)**

---

#### **Second-Order Optimization Methods**

Use gradient AND Hessian (second derivative) information.

**1. Newton's Method:**

**Update Rule:**
```
θ(t+1) = θ(t) - [H(θ)]⁻¹ · ∇f(θ)
```

Where `H(θ)` is the Hessian matrix (matrix of second derivatives):
```
H_ij = ∂²f / ∂θᵢ∂θⱼ
```

**Advantages:**
- Faster convergence (quadratic)
- No learning rate needed (unit step)
- More precise direction

**Limitations:**
- Computing H⁻¹ is O(n³) — expensive for large n
- Requires positive definite Hessian

**Example (SciPy):**
```python
from scipy.optimize import minimize
result = minimize(f, x0, method='Newton-CG', jac=grad_f, hess=hess_f)
```

---

#### **Comparison: First-order vs Second-order**

| Feature | First-Order | Second-Order |
|---|---|---|
| Information Used | Gradient only | Gradient + Hessian |
| Memory | Low | High (O(n²)) |
| Convergence | Linear | Quadratic |
| Cost per iteration | O(n) | O(n³) |
| Scalability | High | Low |
| Examples | GD, SGD, Adam | Newton, L-BFGS |

#### **Conclusion:**
First-order methods are preferred for large-scale ML problems due to scalability. Second-order methods are used for smaller problems where high precision and fast convergence are critical.

---

### Q7. Explain Newton's Method and Conjugate Gradient Descent for optimization. (16 Marks)

#### **Part A: Newton's Method**

**Definition:**
Newton's Method (Newton-Raphson) is a second-order optimization algorithm that uses both gradient and Hessian information to find the optimal parameters.

**Core Formula:**
```
θ(t+1) = θ(t) - [∇²f(θ)]⁻¹ · ∇f(θ)
```

**Intuition:** Instead of following the gradient (slope), Newton's method also accounts for the curvature of the loss surface.

**Algorithm Steps:**
1. Initialize θ₀
2. Compute gradient ∇f(θ)
3. Compute Hessian H = ∇²f(θ)
4. Compute H⁻¹ (inverse of Hessian)
5. Update: θ = θ - H⁻¹ · ∇f(θ)
6. Repeat until |∇f(θ)| < ε

**Newton Step Direction:**
```
p_Newton = -H⁻¹ · ∇f
```

**Convergence:** Quadratic (extremely fast near optimum)

**Example:**
```python
from scipy.optimize import minimize
import numpy as np

def f(x): return (x[0]-3)**2 + (x[1]-5)**2
def grad(x): return np.array([2*(x[0]-3), 2*(x[1]-5)])
def hess(x): return np.array([[2, 0], [0, 2]])

res = minimize(f, [0,0], method='Newton-CG', jac=grad, hess=hess)
print(res.x)  # [3, 5]
```

**Advantages:**
- Quadratic convergence rate
- Precise solution
- No learning rate

**Limitations:**
- Expensive: O(n³) for matrix inversion
- Requires positive definite Hessian
- Not suitable for large-scale problems

---

#### **Part B: Conjugate Gradient Descent (CGD)**

**Definition:**
CGD is a first-order method that uses conjugate directions (A-orthogonal directions) rather than the steepest descent direction, ensuring non-interference between search directions.

**Key Concept — Conjugate Directions:**
Two vectors d₁ and d₂ are A-conjugate if:
```
d₁ᵀ · A · d₂ = 0
```

**Algorithm (Fletcher-Reeves):**
1. Start: d₀ = -∇f(x₀)
2. Line search: `α(k) = argmin f(x(k) + α·d(k))`
3. Update: `x(k+1) = x(k) + α(k) · d(k)`
4. Compute new gradient: `g(k+1) = ∇f(x(k+1))`
5. Compute β: `β(k) = ||g(k+1)||² / ||g(k)||²`
6. New direction: `d(k+1) = -g(k+1) + β(k) · d(k)`
7. Repeat

**CGD vs Gradient Descent:**
```
GD:   Follows steepest descent — zigzags
CGD:  Follows conjugate directions — smoother path
```

**Advantages:**
- No Hessian storage required
- Converges in at most n steps (quadratic functions)
- Efficient for large sparse systems

**Limitations:**
- Requires restarts for non-quadratic functions
- Less effective for highly non-convex problems

**Applications in ML:**
- Training SVMs
- Solving linear systems
- Neural network training (limited)

#### **Conclusion:**
Newton's Method provides quadratic convergence but is computationally expensive. CGD offers a practical middle ground — efficient convergence without the cost of Hessian inversion, making it suitable for medium-scale ML problems.

---

### Q8. Explain Trust-Region Methods and L-BFGS Algorithm for optimization in machine learning. (16 Marks)

#### **Part A: Trust-Region Methods**

**Definition:**
Trust-Region methods define a region around the current point where a simpler model (quadratic approximation) can be trusted to accurately represent the objective function. The optimization step is constrained within this region.

**Core Idea:**
```
min  m(p) = f(x) + ∇f(x)ᵀp + ½pᵀBp
subject to: ||p|| ≤ Δ
```

Where:
- `p` = step direction
- `B` = approximation of Hessian
- `Δ` = trust-region radius (Δ > 0)

**Algorithm:**
1. Set initial Δ₀, tolerance ε
2. Build quadratic model m(p) around current x
3. Solve trust-region subproblem to find step p
4. Compute actual vs predicted reduction ratio:
   ```
   ρ = [f(x) - f(x+p)] / [m(0) - m(p)]
   ```
5. If ρ ≥ η (typically 0.1): Accept step, x = x + p
6. Update Δ based on ρ:
   - ρ < 0.25: shrink Δ (Δ = 0.25 × ||p||)
   - ρ > 0.75: expand Δ (Δ = min(2Δ, Δ_max))
7. Repeat

**Diagram:**
```
Current point x
     |
     |--- Trust Region (circle of radius Δ)
     |         ___
     |       /     \
     |      | model |----> step p
     |       \_____/
     |
     Accept or Reject based on ρ
```

**Advantages:**
- Globally convergent
- Handles non-convex regions robustly
- Automatically adjusts step size
- Suitable for noisy gradients

**Limitations:**
- Solving subproblem is computationally intensive
- Complex implementation

---

#### **Part B: L-BFGS (Limited-Memory BFGS)**

**Definition:**
L-BFGS is a quasi-Newton optimization method that approximates the inverse Hessian using only a limited history of gradients, making it memory-efficient for large-scale problems.

**BFGS Update:**
Full BFGS stores the full n×n Hessian approximation. Update rule:
```
H(k+1) = (I - ρ(k)s(k)y(k)ᵀ)H(k)(I - ρ(k)y(k)s(k)ᵀ) + ρ(k)s(k)s(k)ᵀ
```

Where:
- `s(k) = x(k+1) - x(k)` (parameter change)
- `y(k) = ∇f(k+1) - ∇f(k)` (gradient change)
- `ρ(k) = 1 / (y(k)ᵀs(k))`

**L-BFGS Improvement:**
- Stores only last m pairs of (s(k), y(k)), typically m = 5–20
- Memory: O(mn) instead of O(n²)
- Uses two-loop recursion to compute H⁻¹∇f

**Two-Loop Recursion (L-BFGS):**
```
q = ∇f(x)
for i = k-1 down to k-m:
    α(i) = ρ(i) · s(i)ᵀ · q
    q = q - α(i) · y(i)
r = H₀ · q
for i = k-m up to k-1:
    β = ρ(i) · y(i)ᵀ · r
    r = r + s(i) · (α(i) - β)
return r   (search direction = -r)
```

**Algorithm Steps:**
1. Initialize x₀, m (memory size)
2. Compute gradient ∇f(x)
3. Use two-loop recursion to get search direction p
4. Line search to find α: minimize f(x + α·p)
5. Update: x = x + α·p
6. Store (s, y) pair; discard oldest if > m pairs
7. Repeat

**Case Study (SciPy L-BFGS-B):**
```python
from scipy.optimize import minimize
import numpy as np

def rosenbrock(x):
    return sum(100*(x[1:]-x[:-1]**2)**2 + (1-x[:-1])**2)

def grad_rosenbrock(x):
    g = np.zeros_like(x)
    g[:-1] += -400*x[:-1]*(x[1:]-x[:-1]**2) - 2*(1-x[:-1])
    g[1:] += 200*(x[1:]-x[:-1]**2)
    return g

result = minimize(rosenbrock, np.zeros(10),
                  method='L-BFGS-B', jac=grad_rosenbrock,
                  options={'maxiter': 1000})
print(result.x)
```

**Comparison: L-BFGS vs Other Methods**

| Feature | GD | Newton | L-BFGS |
|---|---|---|---|
| Memory | O(n) | O(n²) | O(mn) |
| Convergence | Linear | Quadratic | Superlinear |
| Hessian | Not used | Exact | Approximated |
| Scalability | High | Low | Medium-High |

**Advantages of L-BFGS:**
- Memory efficient
- Superlinear convergence
- No exact Hessian needed
- Excellent for batch/offline learning

**Limitations:**
- Not suitable for online/stochastic settings
- Performance depends on m value
- May fail in highly non-convex settings

#### **Conclusion:**
Trust-region methods offer robust convergence by controlling step size adaptively. L-BFGS combines the accuracy of Newton-like methods with the memory efficiency needed for large-scale ML, making it the method of choice for batch optimization of large models.

---

### Q9. Explain Convex vs Non-Convex functions. Discuss the challenges in non-convex optimization and methods to handle them. (16 Marks)

#### **Definition**
A function f: ℝⁿ → ℝ is **convex** if for all x, y ∈ ℝⁿ and λ ∈ [0,1]:
```
f(λx + (1-λ)y) ≤ λf(x) + (1-λ)f(y)
```

A function is **non-convex** if this condition is violated — i.e., the line segment between two points may go below the function.

---

#### **Properties of Convex Functions**

1. Any local minimum is a global minimum
2. The set of global minima is convex
3. f is convex iff its Hessian H ≥ 0 (positive semi-definite)
4. Sublevel sets {x: f(x) ≤ c} are convex sets

**Convexity Test:**
- First-order: `f(y) ≥ f(x) + ∇f(x)ᵀ(y-x)`
- Second-order: `∇²f(x) ≥ 0`

---

#### **Challenges in Non-Convex Optimization**

| Challenge | Description |
|---|---|
| Local Minima | Multiple sub-optimal solutions |
| Saddle Points | Gradient = 0 but not minimum |
| Plateaus | Flat regions with near-zero gradients |
| Sharp Minima | Generalizes poorly |
| Vanishing Gradients | Near-zero gradients in deep networks |

---

#### **Methods to Handle Non-Convex Optimization**

**1. Random Restarts:**
- Run optimizer multiple times with different initializations
- Select solution with lowest loss

**2. Momentum-Based Methods:**
- Helps escape saddle points and local minima
- SGD + momentum, Adam

**3. Adaptive Learning Rate:**
- Adam, RMSprop adjust lr per parameter
- Helps navigate complex loss landscapes

**4. Batch Normalization:**
- Smooths the loss landscape
- Makes optimization more tractable

**5. Metaheuristic Methods:**
- Genetic Algorithms, Simulated Annealing
- Global search without gradient information

**6. Curriculum Learning:**
- Start with easy samples, progressively add harder ones

---

#### **Examples**

| Convex Problems | Non-Convex Problems |
|---|---|
| Linear Regression | Deep Neural Networks |
| SVM (hard margin) | RNN, LSTM |
| Logistic Regression | CNN |
| Lasso, Ridge | GANs |

#### **Conclusion:**
While convex optimization has strong theoretical guarantees, most practical ML problems — especially deep learning — are non-convex. Modern optimizers like Adam with careful initialization and regularization make non-convex optimization tractable in practice.

---

### Q10. Case Study: Implement and explain optimization using BFGS/L-BFGS in SciPy. (16 Marks)

*(This is a full case study as mentioned in the syllabus)*

#### **Introduction**
BFGS (Broyden-Fletcher-Goldfarb-Shanno) is a quasi-Newton optimization method. L-BFGS is its memory-limited variant. SciPy provides both through `scipy.optimize.minimize`.

---

#### **Case Study: Fitting a Neural Network with L-BFGS using SciPy**

**Problem:** Minimize the Rosenbrock function — a classic non-convex benchmark:
```
f(x,y) = (1-x)² + 100(y-x²)²
```
Global minimum at (1, 1) with f(1,1) = 0.

---

#### **Step-by-Step Implementation**

```python
import numpy as np
from scipy.optimize import minimize
import matplotlib.pyplot as plt

# Step 1: Define the objective function
def rosenbrock(x):
    return sum(100*(x[1:]-x[:-1]**2)**2 + (1-x[:-1])**2)

# Step 2: Define the gradient (Jacobian)
def rosenbrock_grad(x):
    xm = x[1:-1]
    xm_m1 = x[:-2]
    xm_p1 = x[2:]
    der = np.zeros_like(x)
    der[1:-1] = 200*(xm-xm_m1**2) - 400*(xm_p1-xm**2)*xm - 2*(1-xm)
    der[0] = -400*x[0]*(x[1]-x[0]**2) - 2*(1-x[0])
    der[-1] = 200*(x[-1]-x[-2]**2)
    return der

# Step 3: Initial point
x0 = np.array([-1.5, 1.5])

# Step 4: Optimize using BFGS
result_bfgs = minimize(rosenbrock, x0, 
                       method='BFGS', 
                       jac=rosenbrock_grad,
                       options={'gtol': 1e-8, 'disp': True})

# Step 5: Optimize using L-BFGS-B
result_lbfgs = minimize(rosenbrock, x0, 
                        method='L-BFGS-B', 
                        jac=rosenbrock_grad,
                        options={'ftol': 1e-15, 'gtol': 1e-8, 'disp': True})

# Step 6: Print results
print("=== BFGS Results ===")
print(f"Optimal x: {result_bfgs.x}")
print(f"Minimum f: {result_bfgs.fun}")
print(f"Iterations: {result_bfgs.nit}")
print(f"Function evaluations: {result_bfgs.nfev}")

print("\n=== L-BFGS-B Results ===")
print(f"Optimal x: {result_lbfgs.x}")
print(f"Minimum f: {result_lbfgs.fun}")
print(f"Iterations: {result_lbfgs.nit}")
```

---

#### **Expected Output:**
```
=== BFGS Results ===
Optimal x: [1.0000000 1.0000000]
Minimum f: 1.9e-16
Iterations: 45
Function evaluations: 63

=== L-BFGS-B Results ===
Optimal x: [1.0000000 1.0000000]
Minimum f: 2.1e-17
Iterations: 38
Function evaluations: 47
```

---

#### **Comparison of Methods on Rosenbrock**

| Method | Iterations | F-evaluations | Final f value |
|---|---|---|---|
| BFGS | 45 | 63 | ~1e-16 |
| L-BFGS-B | 38 | 47 | ~1e-17 |
| Nelder-Mead | 180+ | 300+ | ~1e-10 |
| GD | 10000+ | 10000+ | ~0.01 |

---

#### **ML Application: Logistic Regression with L-BFGS**
```python
from sklearn.linear_model import LogisticRegression

# sklearn uses L-BFGS as default solver for multi-class
model = LogisticRegression(solver='lbfgs', max_iter=1000)
model.fit(X_train, y_train)
```

#### **Advantages of L-BFGS in ML:**
- Efficient for batch learning problems
- No learning rate tuning needed
- Superlinear convergence
- Memory-efficient for high-dimensional problems

#### **Conclusion:**
The L-BFGS case study demonstrates that quasi-Newton methods like L-BFGS provide superior convergence compared to gradient descent with fewer function evaluations, making them ideal for medium-scale ML optimization tasks where batch processing is feasible.

---

# MODULE 3: ADVANCED OPTIMIZATION TECHNIQUES {#module-3}

## ⭐ IMPORTANT 16-MARK QUESTIONS

---

### Q11. Explain Regularization Techniques: L1 (Lasso), L2 (Ridge), and Elastic Net. Compare them with examples. (16 Marks)

#### **Definition**
**Regularization** is a technique to prevent overfitting by adding a penalty term to the loss function, constraining model complexity.

**General Form:**
```
J_reg(θ) = J(θ) + λ · Ω(θ)
```

Where:
- `J(θ)` = original loss (e.g., MSE)
- `λ` = regularization strength (hyperparameter)
- `Ω(θ)` = regularization term

---

#### **1. L1 Regularization (Lasso)**

**Full Name:** Least Absolute Shrinkage and Selection Operator

**Penalty Term:**
```
Ω(θ) = ||θ||₁ = Σ|θⱼ|
```

**Total Loss:**
```
J_lasso = MSE + λ · Σ|θⱼ|
```

**Update Rule (subgradient):**
```
θⱼ = θⱼ - α[∂J/∂θⱼ + λ · sign(θⱼ)]
```

**Key Properties:**
- Produces **sparse solutions** (drives many weights to exactly 0)
- Performs **automatic feature selection**
- Useful when many features are irrelevant

**Geometric Interpretation:**
L1 constraint region is a diamond — corners lie on axes, leading to sparse solutions.

```
    θ₂
     |   /
     |  /  Loss contour
     | / X = optimal (on corner)
     |/_______ θ₁
     Diamond = L1 constraint
```

**Python:**
```python
from sklearn.linear_model import Lasso
model = Lasso(alpha=0.1)
model.fit(X_train, y_train)
print(model.coef_)  # Many zeros!
```

---

#### **2. L2 Regularization (Ridge)**

**Penalty Term:**
```
Ω(θ) = ||θ||₂² = Σθⱼ²
```

**Total Loss:**
```
J_ridge = MSE + λ · Σθⱼ²
```

**Closed Form Solution:**
```
θ = (XᵀX + λI)⁻¹ · Xᵀy
```

**Update Rule:**
```
θⱼ = θⱼ(1 - αλ) - α · ∂J/∂θⱼ
```

**Key Properties:**
- Shrinks all weights toward 0 but doesn't zero them out
- Works well when all features contribute
- More stable solution (λI prevents matrix singularity)

**Geometric Interpretation:**
L2 constraint region is a circle — smooth boundary, weights shrink uniformly.

```
    θ₂
     |   /
     |  / Loss contour
     | O X = optimal (on curve, not corner)
     |/_______ θ₁
     Circle = L2 constraint
```

**Python:**
```python
from sklearn.linear_model import Ridge
model = Ridge(alpha=1.0)
model.fit(X_train, y_train)
```

---

#### **3. Elastic Net Regularization**

**Definition:** Combines L1 and L2 regularization.

**Penalty Term:**
```
Ω(θ) = λ₁ · Σ|θⱼ| + λ₂ · Σθⱼ²
```

Or using ratio parameter:
```
J_elastic = MSE + α[ρ · ||θ||₁ + (1-ρ)/2 · ||θ||₂²]
```

Where `ρ ∈ [0,1]` controls the mix (ρ=1 → Lasso, ρ=0 → Ridge).

**Key Properties:**
- Produces sparse solutions (like Lasso)
- Handles correlated features (like Ridge)
- Best of both worlds
- Preferred when features are highly correlated

**Python:**
```python
from sklearn.linear_model import ElasticNet
model = ElasticNet(alpha=0.1, l1_ratio=0.5)  # 50-50 mix
model.fit(X_train, y_train)
```

---

#### **Comprehensive Comparison Table**

| Feature | L1 (Lasso) | L2 (Ridge) | Elastic Net |
|---|---|---|---|
| Penalty | Σ\|θⱼ\| | Σθⱼ² | Mix of L1+L2 |
| Sparsity | Yes (many zeros) | No | Partially |
| Feature Selection | Yes | No | Partially |
| Correlated Features | Unstable | Handles well | Handles well |
| Closed Form | No | Yes | No |
| Solution | Sparse | Dense | Semi-sparse |
| Use Case | High dim, irrelevant features | Multicollinearity | Both |

---

#### **Effect on Loss Surface**

```
λ too small → overfitting
λ optimal  → good generalization
λ too large → underfitting (weights → 0)
```

#### **Conclusion:**
L1 Lasso is ideal for feature selection in high-dimensional data. L2 Ridge handles correlated features gracefully with a closed-form solution. Elastic Net combines both advantages and is preferred when both feature selection and multi-collinearity handling are needed simultaneously.

---

### Q12. Explain Hyperparameter Tuning: Grid Search, Random Search, and Bayesian Optimization. Evaluate their advantages. (16 Marks)

#### **Definition**
**Hyperparameters** are parameters not learned during training (e.g., learning rate, batch size, number of layers). **Hyperparameter Tuning** is the process of finding the optimal combination of hyperparameters.

**Objective:**
```
λ* = argmin E[L(f_λ(x), y)]
```

Where λ is the hyperparameter set.

---

#### **1. Grid Search**

**Definition:** Exhaustively searches over a manually specified grid of hyperparameter values.

**Algorithm:**
1. Define discrete values for each hyperparameter
2. Create all combinations (Cartesian product)
3. Train and evaluate model for each combination
4. Select the best combination

**Example:**
```python
from sklearn.model_selection import GridSearchCV
from sklearn.svm import SVC

param_grid = {
    'C': [0.1, 1, 10, 100],
    'gamma': [1, 0.1, 0.01, 0.001],
    'kernel': ['rbf', 'linear']
}

grid = GridSearchCV(SVC(), param_grid, cv=5, scoring='accuracy')
grid.fit(X_train, y_train)
print(grid.best_params_)
print(grid.best_score_)
```

**Complexity:** O(n₁ × n₂ × ... × nₖ) — exponential in number of hyperparameters

**Advantages:**
- Simple to implement
- Guaranteed to find best in defined grid
- Reproducible

**Limitations:**
- Computationally expensive (curse of dimensionality)
- Ignores structure of search space
- Impractical for large spaces

---

#### **2. Random Search**

**Definition:** Samples hyperparameter combinations randomly from defined distributions.

**Key Insight (Bergstra & Bengio, 2012):**
Random search is more efficient than grid search because most hyperparameters are not equally important — random search covers more of the important dimensions.

**Algorithm:**
1. Define distributions for each hyperparameter
2. Sample n random combinations
3. Train and evaluate each
4. Select the best

**Example:**
```python
from sklearn.model_selection import RandomizedSearchCV
from scipy.stats import uniform, randint

param_dist = {
    'n_estimators': randint(10, 500),
    'max_depth': randint(3, 20),
    'learning_rate': uniform(0.001, 0.3)
}

random_search = RandomizedSearchCV(
    estimator=model,
    param_distributions=param_dist,
    n_iter=100,   # number of random samples
    cv=5
)
random_search.fit(X_train, y_train)
```

**Comparison with Grid Search:**
```
Grid:   ● ● ● ● ●
        ● ● ● ● ●      (uniform but misses important regions)
        ● ● ● ● ●

Random: ●  ● ●
           ●    ●      (better coverage of important dimensions)
        ●     ● ●
```

**Advantages:**
- Computationally efficient
- Covers continuous distributions
- Better coverage per evaluation

**Limitations:**
- No guarantee of finding optimum
- Results not reproducible (unless seed is fixed)
- May miss important regions

---

#### **3. Bayesian Optimization**

**Definition:** Uses probabilistic model (surrogate model) to learn the relationship between hyperparameters and performance, then uses an acquisition function to intelligently choose next evaluation points.

**Components:**
1. **Surrogate Model:** Gaussian Process (GP) to model f(λ)
2. **Acquisition Function:** Guides search toward promising regions

**Algorithm:**
1. Evaluate model on initial random points (warm-up)
2. Fit Gaussian Process to observed (λ, performance) pairs
3. Use acquisition function to select next λ:
   ```
   λ_next = argmax Acquisition(λ | observations)
   ```
4. Evaluate model at λ_next
5. Update GP model
6. Repeat steps 3–5

**Acquisition Functions:**

| Function | Formula | Strategy |
|---|---|---|
| Expected Improvement (EI) | E[max(f(λ) - f*, 0)] | Explore + exploit |
| Upper Confidence Bound (UCB) | μ(λ) + κσ(λ) | Controls trade-off |
| Probability of Improvement (PI) | P[f(λ) > f*] | Greedy |

**Implementation:**
```python
from skopt import BayesSearchCV
from skopt.space import Real, Integer, Categorical

search_spaces = {
    'learning_rate': Real(1e-4, 1e-1, prior='log-uniform'),
    'n_estimators': Integer(10, 500),
    'max_depth': Integer(3, 20),
}

bayes_search = BayesSearchCV(
    model, search_spaces, n_iter=50, cv=3
)
bayes_search.fit(X_train, y_train)
```

---

#### **Comparison Table**

| Feature | Grid Search | Random Search | Bayesian Opt |
|---|---|---|---|
| Search Strategy | Exhaustive | Random sampling | Guided/probabilistic |
| Efficiency | Low | Medium | High |
| Overhead | Low | Low | Medium (GP model) |
| Parallelizable | Yes | Yes | Partially |
| Sample Efficiency | Poor | Moderate | Excellent |
| Best for | Small spaces | Medium spaces | Expensive evaluations |
| Library | sklearn | sklearn | skopt, hyperopt |

#### **Conclusion:**
Grid Search is suitable for small search spaces. Random Search is more efficient for medium spaces. Bayesian Optimization is the most sample-efficient method, especially when model evaluation is expensive (deep learning), as it intelligently balances exploration and exploitation.

---

### Q13. Explain Genetic Algorithms and Particle Swarm Optimization (PSO) for ML optimization. (16 Marks)

#### **Part A: Genetic Algorithms (GA)**

**Definition:**
Genetic Algorithms are population-based metaheuristic optimization algorithms inspired by **Darwinian evolution** — natural selection, crossover, and mutation.

**Terminology:**
- **Chromosome/Individual:** Encoded solution (set of hyperparameters)
- **Population:** Set of individuals
- **Fitness Function:** Objective to maximize/minimize (e.g., accuracy)
- **Gene:** Single hyperparameter value

**Algorithm:**
1. **Initialization:** Generate random population of N individuals
2. **Evaluation:** Compute fitness of each individual
3. **Selection:** Select parents based on fitness (e.g., roulette wheel, tournament)
4. **Crossover:** Combine parent chromosomes to create offspring
5. **Mutation:** Randomly alter some genes
6. **Replace:** New generation replaces old
7. **Termination:** Stop if fitness > threshold or max generations reached

**Crossover Types:**
```
Parent 1: [1, 0, 1, 1, 0, 1]
Parent 2: [0, 1, 0, 0, 1, 0]
           --------^
Child 1:  [1, 0, 1, 0, 1, 0]  (single-point crossover)
Child 2:  [0, 1, 0, 1, 0, 1]
```

**Mutation:**
```
Before: [1, 0, 1, 1, 0, 1]
         flip one gene
After:  [1, 0, 1, 0, 0, 1]
```

**Selection Strategies:**
- **Roulette Wheel:** Probability ∝ fitness
- **Tournament:** Best of k randomly selected individuals
- **Elitism:** Always keep best individual

**Python Implementation (for hyperparameter tuning):**
```python
import random

def genetic_algorithm(param_space, fitness_fn, pop_size=50, generations=100):
    # Initialize population
    population = [random.choice(param_space) for _ in range(pop_size)]
    
    for gen in range(generations):
        # Evaluate fitness
        fitness = [fitness_fn(ind) for ind in population]
        
        # Selection (tournament)
        parents = tournament_selection(population, fitness)
        
        # Crossover and mutation
        offspring = crossover_and_mutate(parents)
        
        # Replace population (with elitism)
        population = elitism_replacement(population, offspring, fitness)
    
    return max(population, key=fitness_fn)
```

**Advantages:**
- Global search (avoids local minima)
- No gradient required
- Handles non-differentiable objectives
- Naturally parallel

**Limitations:**
- Computationally expensive
- Many hyperparameters (mutation rate, crossover rate)
- No convergence guarantee

---

#### **Part B: Particle Swarm Optimization (PSO)**

**Definition:**
PSO is a population-based metaheuristic inspired by the **collective behavior of bird flocking and fish schooling**, where particles (solutions) move through the search space guided by their own and the swarm's best experiences.

**Key Variables per Particle:**
- `x(t)` = current position (solution)
- `v(t)` = current velocity
- `pbest` = personal best position
- `gbest` = global best position (across all particles)

**PSO Update Equations:**
```
v(t+1) = w·v(t) + c₁·r₁·(pbest - x(t)) + c₂·r₂·(gbest - x(t))
x(t+1) = x(t) + v(t+1)
```

Where:
- `w` = inertia weight (e.g., 0.7)
- `c₁` = cognitive coefficient (personal pull, e.g., 1.5)
- `c₂` = social coefficient (global pull, e.g., 1.5)
- `r₁, r₂` = random values ∈ [0,1]

**Algorithm:**
1. Initialize N particles with random positions and velocities
2. Evaluate fitness of each particle
3. Update pbest and gbest
4. Update velocities using PSO equation
5. Update positions
6. Repeat until convergence or max iterations

**Diagram:**
```
Particle trajectory:
Start → attracted to pbest
      → attracted to gbest
      → converges near gbest
```

**Python Implementation:**
```python
import numpy as np

def pso(fitness_fn, dim, n_particles=30, max_iter=100):
    # Initialize
    x = np.random.uniform(-5, 5, (n_particles, dim))
    v = np.zeros((n_particles, dim))
    pbest = x.copy()
    pbest_score = np.array([fitness_fn(p) for p in pbest])
    gbest = pbest[np.argmin(pbest_score)]
    
    w, c1, c2 = 0.7, 1.5, 1.5
    
    for _ in range(max_iter):
        r1, r2 = np.random.rand(n_particles, dim), np.random.rand(n_particles, dim)
        v = w*v + c1*r1*(pbest - x) + c2*r2*(gbest - x)
        x = x + v
        
        scores = np.array([fitness_fn(p) for p in x])
        improved = scores < pbest_score
        pbest[improved] = x[improved]
        pbest_score[improved] = scores[improved]
        gbest = pbest[np.argmin(pbest_score)]
    
    return gbest, min(pbest_score)
```

---

#### **Comparison: GA vs PSO**

| Feature | Genetic Algorithm | PSO |
|---|---|---|
| Inspiration | Biological Evolution | Bird Flocking |
| Population | Yes | Yes (particles) |
| Memory | No individual memory | pbest per particle |
| Operations | Selection, Crossover, Mutation | Velocity update only |
| Complexity | Higher | Lower |
| Convergence | Slower | Faster |
| Parallelism | High | High |

#### **Conclusion:**
Genetic Algorithms are powerful for combinatorial and discrete optimization while PSO excels in continuous parameter spaces. Both are derivative-free global search methods ideal for non-differentiable ML objectives like neural architecture search and hyperparameter optimization.

---

### Q14. Explain Simulated Annealing and its role in escaping local minima. (16 Marks)

#### **Definition**
**Simulated Annealing (SA)** is a probabilistic metaheuristic optimization algorithm inspired by the **annealing process in metallurgy** — heating a material and slowly cooling it to reach a low-energy crystalline state.

**Analogy:**
- **Temperature (T):** Controls probability of accepting worse solutions
- **Cooling:** Gradually reducing T → converges to optimal solution
- **Energy:** Objective function value (to be minimized)

---

#### **Core Mechanism**

**Acceptance Probability:**
```
P(accept worse solution) = e^(-ΔE / T)
```

Where:
- `ΔE = E_new - E_current` (positive when new solution is worse)
- `T` = current temperature

**Key Insight:**
- High T → high probability of accepting worse solutions (exploration)
- Low T → low probability of accepting worse solutions (exploitation)
- This allows escape from local minima early, then convergence later

---

#### **Algorithm:**
1. Initialize solution x₀, temperature T₀
2. While T > T_min:
   a. Generate neighbor x_new = neighbor(x_current)
   b. Compute ΔE = f(x_new) - f(x_current)
   c. If ΔE < 0: Accept x_new (better solution)
   d. Else: Accept x_new with probability e^(-ΔE/T)
   e. Cool down: T = α·T (α = 0.95 typically)
3. Return best solution found

**Pseudocode:**
```python
import math, random

def simulated_annealing(objective, x0, T=1000, T_min=0.01, alpha=0.95):
    x = x0
    best = x.copy()
    
    while T > T_min:
        x_new = generate_neighbor(x)  # small perturbation
        delta_E = objective(x_new) - objective(x)
        
        if delta_E < 0:
            x = x_new  # Always accept better
        else:
            prob = math.exp(-delta_E / T)
            if random.random() < prob:
                x = x_new  # Accept worse with probability
        
        if objective(x) < objective(best):
            best = x.copy()
        
        T *= alpha  # Cooling
    
    return best
```

---

#### **Cooling Schedules**

| Schedule | Formula | Description |
|---|---|---|
| Geometric | T(t) = α^t · T₀ | Most common |
| Linear | T(t) = T₀ - c·t | Simple |
| Logarithmic | T(t) = T₀/log(1+t) | Theoretically optimal |
| Exponential | T(t) = T₀·e^(-λt) | Fast cooling |

**Diagram:**
```
Energy
  |     Local min
  |  /\   /\
  | /  \_/  \___  SA can escape
  |/         \__/ via thermal fluctuations
  |_________________ Iterations

Temperature
T |  \
  |   \
  |    \___
  |        \_____ T_min
  |________________ Iterations
```

---

#### **Role in Escaping Local Minima**

1. **Thermal fluctuations:** At high temperature, algorithm accepts uphill moves, allowing escape from local minima.
2. **Gradual exploitation:** As temperature decreases, exploration reduces and algorithm converges.
3. **Global search:** Unlike gradient descent which always goes downhill, SA can traverse energy barriers.

**Energy Landscape:**
```
Energy
     /\       /\
    /  \  /\ /  \
   /    \/  v    \____ Global min
  
  GD gets stuck at \/
  SA can escape via probability
```

---

#### **Advantages:**
- Escapes local minima
- No gradient required
- Simple implementation
- Applicable to combinatorial problems

#### **Limitations:**
- Sensitive to cooling schedule
- Slow convergence
- No guarantee of finding global optimum
- Performance depends on T₀ and α

#### **Applications in ML:**
- Neural architecture search
- Feature selection
- Hyperparameter tuning
- Weight initialization

#### **Conclusion:**
Simulated Annealing is a powerful global optimization technique that escapes local minima through controlled randomness. Its temperature-based acceptance mechanism makes it especially useful for complex non-convex ML optimization problems where gradient-based methods get trapped.

---

### Q15. Explain Adam, RMSprop, Adagrad, and Nadam optimizers for neural network training. (16 Marks)

#### **Introduction**
Adaptive optimizers automatically adjust learning rates per parameter, addressing the limitations of vanilla SGD in training deep neural networks.

---

#### **1. Adagrad (Adaptive Gradient Algorithm)**

**Definition:** Adapts learning rate per parameter based on historical gradient magnitudes — gives larger updates to infrequent parameters, smaller to frequent ones.

**Update Rule:**
```
G(t) = G(t-1) + [∇J(θ)]²      (accumulate squared gradients)
θ = θ - (α / √(G + ε)) · ∇J(θ)
```

Where:
- `G` = sum of squared gradients (diagonal matrix)
- `ε` = small constant (1e-8) to prevent division by zero

**Advantages:**
- Good for sparse data (NLP, embeddings)
- No manual learning rate tuning

**Limitation:**
- Monotonically decreasing learning rate → learning stops prematurely

---

#### **2. RMSprop (Root Mean Square Propagation)**

**Definition:** Fixes Adagrad's diminishing learning rate by using an exponentially weighted moving average of squared gradients.

**Update Rule:**
```
E[g²](t) = β · E[g²](t-1) + (1-β) · [∇J(θ)]²
θ = θ - (α / √(E[g²] + ε)) · ∇J(θ)
```

Where:
- `β` = decay rate (typically 0.9)
- Learning rate adapts per parameter without monotonically decreasing

**Advantages:**
- Stable convergence
- Works well for RNNs
- Handles non-stationary objectives

**Limitations:**
- No bias correction
- Still requires manual α tuning

---

#### **3. Adam (Adaptive Moment Estimation)**

**Definition:** Combines the benefits of Momentum (first moment) and RMSprop (second moment) with bias correction.

**Update Rules:**
```
m(t) = β₁ · m(t-1) + (1-β₁) · ∇J(θ)        [1st moment: mean]
v(t) = β₂ · v(t-1) + (1-β₂) · [∇J(θ)]²     [2nd moment: variance]

m̂(t) = m(t) / (1 - β₁ᵗ)                    [bias correction]
v̂(t) = v(t) / (1 - β₂ᵗ)                    [bias correction]

θ = θ - α · m̂(t) / (√v̂(t) + ε)
```

**Default Hyperparameters:**
- β₁ = 0.9, β₂ = 0.999, ε = 1e-8, α = 0.001

**Intuition:**
- m̂ = adaptive mean gradient (direction)
- v̂ = adaptive variance (scale)
- Bias correction prevents small initial values

**Python:**
```python
# PyTorch
optimizer = torch.optim.Adam(model.parameters(), lr=0.001, betas=(0.9, 0.999))

# TensorFlow
optimizer = tf.keras.optimizers.Adam(learning_rate=0.001)
```

**Advantages:**
- Fast convergence
- Works well across diverse tasks
- Little tuning required
- Handles sparse gradients

**Limitations:**
- Can converge to sharp minima (poor generalization)
- More memory than SGD (stores m and v)

---

#### **4. Nadam (Nesterov-accelerated Adam)**

**Definition:** Nadam replaces the standard momentum in Adam with Nesterov momentum for better convergence.

**Update Rule:**
```
θ = θ - α / (√v̂ + ε) · [β₁·m̂ + (1-β₁)/(1-β₁ᵗ) · ∇J(θ)]
```

**Nadam vs Adam:**
```
Adam:  uses current m̂ (past gradient direction)
Nadam: looks ahead (Nesterov correction) — more accurate
```

---

#### **Comprehensive Comparison Table**

| Feature | SGD | Adagrad | RMSprop | Adam | Nadam |
|---|---|---|---|---|---|
| Adaptive LR | No | Yes | Yes | Yes | Yes |
| Momentum | No | No | No | Yes | Yes (Nesterov) |
| LR Decay | Manual | Monotonic | Exponential | Adaptive | Adaptive |
| Memory | Low | Medium | Medium | High | High |
| Best Use | Simple tasks | Sparse data | RNN | General DL | General DL |
| Convergence | Slow | Medium | Fast | Fast | Fastest |

---

#### **Learning Rate Behavior Diagram**

```
LR
|   Adam/Nadam: per-parameter, adaptive
|   ___________
|  /           \___
|                  (decreases for frequent parameters)
|
|  RMSprop: smoothed
|   ~~~~~~~~~~~
|
|  Adagrad: monotonically decreasing
|   \________
|            \_____
|
|___________________ Parameters/Steps
```

#### **Case Study: Deep Learning Optimizer Comparison (TensorFlow)**
```python
import tensorflow as tf

def build_and_train(optimizer):
    model = tf.keras.Sequential([
        tf.keras.layers.Dense(128, activation='relu', input_shape=(784,)),
        tf.keras.layers.Dense(64, activation='relu'),
        tf.keras.layers.Dense(10, activation='softmax')
    ])
    model.compile(optimizer=optimizer, loss='sparse_categorical_crossentropy',
                  metrics=['accuracy'])
    return model.fit(X_train, y_train, epochs=20, validation_data=(X_val, y_val))

# Compare optimizers
optimizers = {
    'Adam': tf.keras.optimizers.Adam(0.001),
    'SGD': tf.keras.optimizers.SGD(0.01, momentum=0.9),
    'RMSprop': tf.keras.optimizers.RMSprop(0.001),
    'Nadam': tf.keras.optimizers.Nadam(0.001)
}
```

#### **Conclusion:**
Adam is the default choice for most deep learning tasks due to its fast convergence and robustness. Nadam offers slight improvements via Nesterov momentum. Adagrad excels for sparse data (NLP). RMSprop works well for RNNs. The choice depends on the task, data characteristics, and desired trade-off between speed and generalization.

---

# 🔥 TOP EXTRA IMPORTANT QUESTIONS (Overall) {#extra-important}

1. Compare Batch GD, SGD, and Mini-Batch GD with convergence analysis and Python code.
2. Explain Trust-Region Methods with algorithm and advantages.
3. Case Study: L-BFGS optimization using SciPy for Rosenbrock function.
4. Differentiate L1, L2, and Elastic Net regularization with geometry and Python examples.
5. Explain Bayesian Optimization for hyperparameter tuning.
6. Describe Adam optimizer with full mathematical derivation and compare with RMSprop and Adagrad.
7. Explain Simulated Annealing with algorithm and local minima escape mechanism.
8. Genetic Algorithm for ML optimization with selection, crossover, mutation.
9. Explain L-BFGS algorithm with memory efficiency and convergence comparison.
10. Explain PSO and apply it to neural network weight optimization.

---

# ✍️ 2-MARK QUESTIONS AND ANSWERS {#2-mark}

---

**Q1. Indicate the role of Conjugate Gradient Descent Method in optimization problems.**

**Ans:**
Conjugate Gradient Descent minimizes quadratic functions using A-orthogonal (conjugate) search directions. It avoids interference between successive steps, converging in at most n steps for an n-dimensional problem. It is a first-order method that does not require Hessian storage, making it efficient for large-scale problems.

---

**Q2. Depict the steps involved in implementing Newton's Method using SciPy.**

**Ans:**
1. Define objective function f(x)
2. Define gradient (jac) and Hessian (hess)
3. Call: `result = minimize(f, x0, method='Newton-CG', jac=grad, hess=hess)`
4. Access result: `result.x` (optimal), `result.fun` (minimum value)

```python
from scipy.optimize import minimize
result = minimize(f, x0, method='Newton-CG', jac=gradient_fn, hess=hessian_fn)
```

---

**Q3. Illustrate the purpose of L1 regularization (Lasso) in machine learning models.**

**Ans:**
L1 regularization adds `λ·Σ|θⱼ|` to the loss function. Its purpose is:
- **Feature selection:** Drives irrelevant feature weights to exactly zero
- **Sparse models:** Produces interpretable models with few non-zero parameters
- Reduces overfitting in high-dimensional settings

---

**Q4. Differentiate L1 and L2 regularization techniques.**

**Ans:**

| Feature | L1 (Lasso) | L2 (Ridge) |
|---|---|---|
| Penalty | Σ\|θⱼ\| | Σθⱼ² |
| Sparsity | Yes (zeros out weights) | No |
| Feature Selection | Yes | No |
| Closed Form | No | Yes |
| Geometry | Diamond | Circle |
| Use Case | High-dim sparse data | Correlated features |

---

**Q5. Comprehend the concept of Elastic Net regularization.**

**Ans:**
Elastic Net combines L1 and L2 regularization:
```
J = Loss + λ[ρ·||θ||₁ + (1-ρ)/2·||θ||₂²]
```
- ρ controls the balance (0=Ridge, 1=Lasso)
- Handles correlated features better than Lasso
- Produces sparse solutions like Lasso
- Preferred when features are correlated and many are irrelevant

---

**Q6. Summarize the concept of Random Search in optimization.**

**Ans:**
Random Search samples hyperparameter combinations randomly from defined distributions over a specified number of iterations. Unlike Grid Search, it doesn't try all combinations, making it more efficient. Key advantage: covers more of the important hyperparameter space since most ML models are insensitive to many hyperparameters (Bergstra & Bengio, 2012). Implemented via `RandomizedSearchCV` in sklearn.

---

**Q7. Discuss the concept of Simulated Annealing in optimization problems.**

**Ans:**
SA is a probabilistic metaheuristic inspired by annealing in metallurgy. It:
1. Starts at high temperature T
2. Accepts worse solutions with probability `e^(-ΔE/T)`
3. Gradually cools (reduces T)
4. Converges to near-optimal solution

This allows escaping local minima (at high T) while converging to optima (at low T). The acceptance probability decreases as T decreases, shifting from exploration to exploitation.

---

**Q8. Clarify the role of Adam optimizer in neural network training.**

**Ans:**
Adam (Adaptive Moment Estimation) maintains:
- **m(t):** Exponential moving average of gradients (1st moment)
- **v(t):** Exponential moving average of squared gradients (2nd moment)
- Applies bias correction to both

Role: Provides per-parameter adaptive learning rates, combining benefits of Momentum (fast convergence) and RMSprop (stability). Default hyperparameters β₁=0.9, β₂=0.999 work well across most tasks. It is the most widely used optimizer in deep learning.

---

**Q9. Give the characteristics of RMSprop optimizer.**

**Ans:**
Key characteristics of RMSprop:
- Uses exponentially weighted moving average of squared gradients
- Formula: `E[g²](t) = β·E[g²](t-1) + (1-β)·[∇J]²`
- Adapts learning rate per parameter
- Prevents Adagrad's monotonically decreasing learning rate
- Default β = 0.9
- Works well for RNNs and non-stationary objectives
- Does not include bias correction (unlike Adam)

---

**Q10. Define Mini-Batch Gradient Descent and state its advantage over Batch and SGD.**

**Ans:**
Mini-Batch GD computes gradients over a small subset (batch) of training data (typically 32–256 samples). Update: `θ = θ - α·(1/b)·Σ∇J(θ; xᵢ, yᵢ)` over batch b.

**Advantages over Batch GD:** Faster per iteration, less memory.
**Advantages over SGD:** More stable updates, GPU-vectorizable, better convergence.
It is the default method in modern deep learning frameworks.

---

**Q11. What is the Trust-Region radius and how is it updated?**

**Ans:**
The Trust-Region radius Δ defines the region where the quadratic model is trusted. It is updated based on the ratio ρ = (actual reduction) / (predicted reduction):
- ρ < 0.25: Shrink Δ (model not trusted)
- 0.25 ≤ ρ ≤ 0.75: Keep Δ
- ρ > 0.75: Expand Δ (model is accurate)
- ρ < η (threshold): Reject step

---

**Q12. What is the key difference between Genetic Algorithms and PSO?**

**Ans:**

| | Genetic Algorithm | PSO |
|---|---|---|
| Inspiration | Biological evolution | Bird flocking |
| Memory | No individual memory | pbest per particle |
| Operators | Selection, Crossover, Mutation | Velocity update |
| Complexity | Higher | Simpler |
| Best for | Discrete/combinatorial | Continuous spaces |

---

# 🎯 LAST DAY REVISION NOTES {#revision}

## ⚡ KEY FORMULAS

### Gradient Descent
```
θ = θ - α · ∇J(θ)
```

### SGD with Momentum
```
v = β·v + α·∇J(θ)
θ = θ - v
```

### Adam
```
m = β₁m + (1-β₁)∇J
v = β₂v + (1-β₂)(∇J)²
m̂ = m/(1-β₁ᵗ),  v̂ = v/(1-β₂ᵗ)
θ = θ - α·m̂/(√v̂ + ε)
```

### RMSprop
```
E[g²] = β·E[g²] + (1-β)·(∇J)²
θ = θ - α/(√E[g²]+ε) · ∇J
```

### Adagrad
```
G += (∇J)²
θ = θ - α/(√G+ε) · ∇J
```

### L1 Regularization (Lasso)
```
J = Loss + λ·Σ|θⱼ|
```

### L2 Regularization (Ridge)
```
J = Loss + λ·Σθⱼ²
θ = (XᵀX + λI)⁻¹Xᵀy  [closed form]
```

### Elastic Net
```
J = Loss + λ[ρ·||θ||₁ + (1-ρ)/2·||θ||₂²]
```

### Newton's Method
```
θ = θ - H⁻¹ · ∇f
```

### PSO Velocity Update
```
v = w·v + c₁r₁(pbest-x) + c₂r₂(gbest-x)
x = x + v
```

### Simulated Annealing Acceptance
```
P = e^(-ΔE/T)
```

### Convexity Condition
```
f(λx + (1-λ)y) ≤ λf(x) + (1-λ)f(y)
```

---

## ⚡ KEY DIFFERENCES (EXAM FAVORITES)

### GD vs SGD vs Mini-Batch
| | Batch GD | SGD | Mini-Batch |
|---|---|---|---|
| Data | Full | 1 sample | b samples |
| Speed | Slow | Fast | Balanced |
| Stability | High | Low | Medium |

### L1 vs L2
| | L1 | L2 |
|---|---|---|
| Penalty | \|θ\| | θ² |
| Sparsity | Yes | No |
| Closed form | No | Yes |

### Grid vs Random vs Bayesian
| | Grid | Random | Bayesian |
|---|---|---|---|
| Strategy | Exhaustive | Random | Guided (GP) |
| Efficiency | Low | Medium | High |

### First-Order vs Second-Order
| | First-Order | Second-Order |
|---|---|---|
| Uses | Gradient | Gradient + Hessian |
| Memory | O(n) | O(n²) |
| Convergence | Linear | Quadratic |

---

## ⚡ MUST-KNOW KEYWORDS

**Module 1:** Gradient Descent, Learning Rate, Convergence, Mini-Batch, SGD, Momentum, SciPy, TensorFlow, PyTorch, Epoch, Loss Function

**Module 2:** Convex, Non-Convex, Hessian, Newton's Method, Conjugate Gradient, L-BFGS, Trust-Region, Quasi-Newton, BFGS update, Superlinear convergence

**Module 3:** Lasso, Ridge, Elastic Net, Sparsity, Regularization, Grid Search, Random Search, Bayesian Optimization, Gaussian Process, Acquisition Function, Genetic Algorithm, PSO, Simulated Annealing, Adam, RMSprop, Adagrad, Nadam, Bias Correction, Adaptive Learning Rate

---

## ⚡ QUICK MEMORY AIDS

- **Adam = Momentum + RMSprop + Bias Correction**
- **L-BFGS = BFGS + Limited Memory (stores last m pairs)**
- **Elastic Net = L1 + L2**
- **Bayesian Opt = Surrogate Model + Acquisition Function**
- **SA = Gradient-free + Temperature-based acceptance**
- **GA = Population + Selection + Crossover + Mutation**
- **PSO = Particles + pbest + gbest + Velocity Update**
- **Trust-Region = Constrain step within radius Δ**
- **Newton's Method = Gradient / Hessian (quadratic convergence)**

---

## ⚡ OPTIMIZER DEFAULT HYPERPARAMETERS

| Optimizer | Key Params | Default Values |
|---|---|---|
| SGD | lr, momentum | 0.01, 0.9 |
| Adam | lr, β₁, β₂, ε | 0.001, 0.9, 0.999, 1e-8 |
| RMSprop | lr, β | 0.001, 0.9 |
| Adagrad | lr | 0.01 |
| Nadam | lr, β₁, β₂ | 0.002, 0.9, 0.999 |

---

## ⚡ SciPy Methods Reference

| Method | Type | Use |
|---|---|---|
| BFGS | Quasi-Newton | General unconstrained |
| L-BFGS-B | Quasi-Newton | Large-scale, bound constraints |
| Newton-CG | Newton | Requires Hessian |
| CG | Conjugate Gradient | Large sparse |
| Nelder-Mead | Derivative-free | Non-smooth |
| trust-ncg | Trust-region | Convex |

---

> 🌟 **ALL THE BEST FOR YOUR EXAM!**
> 
> Remember: Read the question carefully, write definitions first, then explanation, include formulas and diagrams where possible, and end with a conclusion.
> 
> You've got this! 💪
