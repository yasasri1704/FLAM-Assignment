# FLAM-Assignment
Python implementation for estimating θ, M, and X of a parametric curve from given xy data using nonlinear optimization.
#We were given a parametric curve:
```
x(t) = t*cos(θ) - e^(M|t|) * sin(0.3t) * sin(θ) + X
y(t) = 42 + t*sin(θ) + e^(M|t|) * sin(0.3t) * cos(θ)
```
Here, θ is a rotation angle (between 0° and 50°), M controls how fast a wiggle grows or shrinks (between -0.05 and 0.05), and X is a horizontal shift (between 0 and 100). The parameter t sweeps from 6 to 60 and draws the curve, but we were not told which t value belongs to which data point. We were only given `xy_data.csv`, a file of 1500 (x, y) points, in no particular order. The task was to figure out θ, M, and X purely from these points.

## Final Answer

We found:

```
θ = 30°   (which is π/6 radians)
M = 0.03
X = 55
```

When we plug these back into the original formula and compare against the 1500 given points, the average error is about 0.0000035, which is essentially zero. This tells us the answer is exact, not just a good approximation.

The final equation, ready to paste into Desmos, is:

```
(t*cos(30π/180) - e^(0.03|t|)*sin(0.3t)*sin(30π/180) + 55, 42 + t*sin(30π/180) + e^(0.03|t|)*sin(0.3t)*cos(30π/180))
```

with domain 6 ≤ t ≤ 60.

## How We Solved It

### Step 1: Looking at the data first

Before doing any math, we loaded `xy_data.csv` and checked it. It has 1500 rows with no missing values, x ranges roughly from 60 to 110, and y ranges roughly from 46 to 70. We also checked whether the rows were already sorted by t, since if row 1 had the smallest t, row 2 the next, and so on, the problem would be much simpler. We tested this by checking how often the x-value increases from one row to the next. It happened only about half the time, which means the data is essentially shuffled. So we could not assume that row order tells us anything about t, and we had to find another way to recover it.

### Step 2: Writing the given formula as code

This part is just typing the assignment's own formula into Python, with no outside help needed:

```
g(t, M) = e^(M|t|) * sin(0.3t)

x(t, θ, M, X) = t*cos(θ) - g(t,M)*sin(θ) + X
y(t, θ, M, X) = 42 + t*sin(θ) + g(t,M)*cos(θ)
```

### Step 3: Spotting that this is really a rotation

This was the key insight that made the whole problem solvable quickly. If we move X and 42 to the other side of the equations, we get:

```
x - X   = t*cos(θ) - g(t)*sin(θ)
y - 42  = t*sin(θ) + g(t)*cos(θ)
```

This is exactly the formula for rotating a point (t, g(t)) by an angle θ. In matrix form:

```
[ x - X  ]     [ cos(θ)   -sin(θ) ]   [   t   ]
[ y - 42 ]  =  [ sin(θ)    cos(θ) ] * [ g(t)  ]
```

That 2x2 matrix is called a rotation matrix. A basic fact from linear algebra (see Strang, "Introduction to Linear Algebra", chapter on orthogonal matrices) is that rotation matrices can always be undone: rotating by θ can be reversed by rotating by -θ. This is not something we invented, it is a standard property of all rotation matrices.

We used this fact to write down a formula that goes the other way, from (x, y) back to (t, g(t)), for any guess of θ and X:

```
t̂ =  (x - X)*cos(θ) + (y - 42)*sin(θ)
ĝ = -(x - X)*sin(θ) + (y - 42)*cos(θ)
```

This step is important because, without it, we would have had to treat all 1500 unknown t-values as separate variables to search for, which is very slow. Instead, once we guess θ and X, we get t and g(t) immediately with simple algebra. This shrinks the problem from "1500+ unknowns" down to "just 2 unknowns" (θ and X), and this specific shortcut is our own reasoning applied to this problem.

### Step 4: Solving for M separately

Once we have a guess for θ and X, the formula above gives us t̂ and ĝ for every point. If θ, X, and M are all correct, then ĝ should match g(t̂, M) almost exactly. So we can ask: for this guess of θ and X, what single value of M makes g(t̂, M) match ĝ as closely as possible? This is now just a 1-variable problem, much simpler than solving for everything together.

This idea of pulling out one variable and solving it separately from the rest is a known optimization technique called variable projection (Golub, G. and Pereyra, V., 1973, "The Differentiation of Pseudo-Inverses and Nonlinear Least Squares Problems Whose Variables Separate"). We used Python's `scipy.optimize.minimize_scalar` function to actually carry out this 1-D search, which internally uses a classic method called Brent's method (Brent, R., 1973, "Algorithms for Minimization Without Derivatives").

### Step 5: Searching for the best θ and X

Now the problem only has 2 unknowns left: θ and X (M is found automatically for any θ, X we try, using Step 4). A simple guess-and-check search could get stuck on an answer that looks good but is not actually the best one, since the error surface has some bumps in it. To search properly, we used a well-known global optimization algorithm called Differential Evolution (Storn, R. and Price, K., 1997, "Differential Evolution: A Simple and Efficient Heuristic for Global Optimization over Continuous Spaces"). It works a bit like evolution: it keeps a group of guesses, mixes and mutates them, and gradually the whole group converges toward the best answer. We used the `scipy.optimize.differential_evolution` function for this, and restricted the search to the ranges given in the assignment (0° to 50° for θ, 0 to 100 for X), since we know the answer must fall inside those bounds.

This search converged to θ ≈ 30°, X ≈ 55, and M ≈ 0.03, with almost no error.

### Step 6: Polishing the final numbers

To clean up any tiny leftover imprecision, we ran one more quick refinement using a standard least-squares solver, which fits θ, M, and X together one last time. This uses an algorithm called Trust Region Reflective (Branch, M.A., Coleman, T.F., and Li, T., 1999, "A Subspace, Interior, and Conjugate Gradient Method for Large-Scale Bound-Constrained Minimization Problems"), available in Python as `scipy.optimize.least_squares`. This step gave very precise numbers that rounded cleanly to θ = 30°, M = 0.03, and X = 55, confirming these were the exact original values rather than approximations.

### Step 7: Checking our answer

We did not just trust the optimizer blindly. We checked the answer in a few ways. First, we recomputed t for every data point using the formula from Step 3, and confirmed all the recovered t values landed between 6 and 60, exactly as expected. Second, we measured the error between our fitted curve and the real data, which came out to about 0.0000035 on average, essentially zero. Third, we "un-rotated" the data using our fitted θ and X, and plotted it against the plain wiggle function g(t, M). If our answer is correct, this un-rotated data should sit exactly on top of that simple curve, and it did. Fourth, we plotted the raw data against our fitted curve directly, and they overlapped almost perfectly. Finally, we pasted the final equation into Desmos and compared the shape visually against a plot of the raw data, and the two matched exactly, including the same S-shaped wiggle and the same bump near the end.

## What Is Our Own Work vs. What Is Standard

The overall strategy, and every step of connecting it to this specific problem, is our own reasoning: noticing the rotation structure hidden in the given formula, deriving the "undo the rotation" equations, deciding to profile out M, and choosing what to search over and how to verify the result.

What is not our invention, and is clearly cited above, is the underlying math and algorithms we relied on: the fact that rotation matrices can be undone by transposing them (Strang), the idea of solving for one variable separately from the rest (Golub and Pereyra), Brent's method for 1-D searches, the Differential Evolution algorithm for global search (Storn and Price), and the Trust Region Reflective algorithm for the final refinement (Branch, Coleman, and Li). We used these through Python's SciPy library rather than implementing them from scratch, since they are standard, well-tested tools for exactly this kind of problem.

## Files in This Repository

- `solve_curve.py`: the complete Python script, covering data loading, the math derivation, the global search, the final refinement, verification, and plotting.
- `xy_data.csv`: the original data given in the assignment.
- `curve_fit_result.png`: plots produced by running the script, showing the fitted curve against the data, the per-point error, the recovered t values, and the un-rotated data check.
- `README.md`: this file.

## How to Run

```
pip install numpy pandas scipy matplotlib
python3 solve_curve.py
```
