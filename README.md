# Chaos Theory Explorer

An interactive browser-based visualization tool for exploring fundamental concepts in chaos theory, dynamical systems, and nonlinear mathematics. No external dependencies -- pure HTML, CSS, and JavaScript with Canvas rendering.

Open `index.html` in any modern browser to begin exploring.

## Visualization Modes

### 1. Strange Attractors (3D)

Strange attractors are sets toward which a dynamical system evolves over time. Despite being deterministic, these systems exhibit sensitive dependence on initial conditions.

**Lorenz Attractor**

Derived from a simplified model of atmospheric convection. The system is defined by:

    dx/dt = sigma * (y - x)
    dy/dt = x * (rho - z) - y
    dz/dt = x * y - beta * z

Classic parameters: sigma=10, rho=28, beta=8/3. When rho > 24.74, the system exhibits chaotic behavior, producing the iconic butterfly-shaped attractor.

**Rossler Attractor**

Designed by Otto Rossler as a simpler system that still produces chaotic behavior:

    dx/dt = -y - z
    dy/dt = x + a * y
    dz/dt = b + z * (x - c)

The attractor has a single spiral lobe with an occasional secondary loop.

**Chen Attractor**

A system related to but distinct from the Lorenz attractor, discovered by Guanrong Chen:

    dx/dt = a * (y - x)
    dy/dt = (c - a) * x - x * z + c * y
    dz/dt = x * y - b * z

**Aizawa Attractor**

A six-parameter system producing a torus-like shape with chaotic trajectories:

    dx/dt = (z - b) * x - d * y
    dy/dt = d * x + (z - b) * y
    dz/dt = c + a * z - z^3/3 - (x^2 + y^2)(1 + e*z) + f * z * x^3

**Thomas Attractor**

A system with cyclic symmetry and a single parameter controlling dissipativity:

    dx/dt = sin(y) - b * x
    dy/dt = sin(z) - b * y
    dz/dt = sin(x) - b * z

When b is small, the system is weakly dissipative and produces labyrinthine trajectories.

### 2. Bifurcation Diagram

The logistic map is the canonical example of how simple equations can produce complex behavior:

    x(n+1) = r * x(n) * (1 - x(n))

As the parameter r increases from 0 to 4:
- For r < 3: the system converges to a single fixed point
- At r = 3: period-doubling bifurcation occurs
- Between r = 3 and r ~ 3.57: successive period doublings (2, 4, 8, 16...)
- At r ~ 3.57: onset of chaos (the Feigenbaum point)
- For r > 3.57: chaotic behavior with periodic windows

The **Feigenbaum constant** (delta ~ 4.6692) describes the ratio of successive bifurcation intervals and is universal across many chaotic systems.

The diagram is rendered using density accumulation -- brighter regions indicate values visited more frequently by the orbit.

### 3. Mandelbrot and Julia Sets

The Mandelbrot set is defined as the set of complex numbers c for which the iteration:

    z(n+1) = z(n)^2 + c,  z(0) = 0

remains bounded. Points inside the set never escape to infinity.

**Smooth coloring** is achieved using the normalized iteration count:

    nu = log(log(|z|) / log(2)) / log(2)
    smooth_iter = n + 1 - nu

This eliminates the banding artifacts of simple iteration counting.

**Julia sets** are the boundary of the set of points z(0) for which the same iteration (with fixed c) remains bounded. Each point c in the complex plane produces a unique Julia set. Points inside the Mandelbrot set produce connected Julia sets; points outside produce disconnected (Cantor dust) Julia sets.

### 4. Cellular Automata

Elementary cellular automata (Stephen Wolfram, 1983) operate on a 1D grid of binary cells. Each cell's next state depends on its current state and its two neighbors, giving 2^3 = 8 possible neighborhood configurations and 2^8 = 256 possible rules.

**Notable rules:**
- **Rule 30**: Produces chaotic, aperiodic behavior from a single cell. Used as a random number generator.
- **Rule 90**: Produces the Sierpinski triangle fractal. Equivalent to XOR of left and right neighbors.
- **Rule 110**: Proven to be Turing complete (Matthew Cook, 2004). Supports universal computation.
- **Rule 184**: Models basic traffic flow. Exhibits a phase transition between free flow and congestion.

Wolfram classified all 256 rules into four classes:
1. Uniform final state
2. Periodic structures
3. Chaotic, aperiodic behavior
4. Complex structures (edge of chaos)

### 5. Double Pendulum

A double pendulum is a pendulum attached to the end of another pendulum. Its equations of motion are derived from the Lagrangian:

    L = T - V (kinetic energy minus potential energy)

The resulting equations of motion are coupled second-order nonlinear ODEs. The system is chaotic for sufficiently large initial angles.

**Sensitivity to initial conditions** is demonstrated by running multiple pendulums with initial angles differing by as little as 0.001 radians. Despite starting nearly identically, the trajectories diverge exponentially over time -- this is the hallmark of chaos.

The **Lyapunov exponent** measures the rate of this divergence. A positive Lyapunov exponent indicates chaos, meaning nearby trajectories separate exponentially: d(t) ~ d(0) * e^(lambda * t).

## Key Concepts

**Deterministic Chaos**: Systems governed by deterministic rules that nonetheless produce unpredictable behavior due to extreme sensitivity to initial conditions.

**Strange Attractors**: Fractal geometric structures in phase space toward which chaotic systems evolve. They have non-integer (fractal) dimension.

**Bifurcation**: A qualitative change in system behavior as a parameter is varied. Period-doubling cascades are a common route to chaos.

**Fractal Dimension**: Strange attractors and fractal sets have non-integer Hausdorff dimension. The Mandelbrot set boundary has dimension 2; the Lorenz attractor has dimension approximately 2.06.

**Universality**: Many of these phenomena (Feigenbaum constants, period-doubling routes to chaos) appear across vastly different physical systems, suggesting deep mathematical universality.

## Controls

- **Tab bar**: Switch between visualization modes
- **Parameter sliders**: Adjust system parameters in real time
- **Mouse drag**: Rotate attractors / pan fractals
- **Scroll wheel**: Zoom in/out
- **Reset**: Return to default parameters
- **Randomize**: Generate random parameter sets (attractors)
- **Color palettes**: Six built-in color schemes (inferno, plasma, viridis, twilight, electric, fire)

## Browser Compatibility

Works in all modern browsers (Chrome, Firefox, Safari, Edge). No build step or dependencies required.
