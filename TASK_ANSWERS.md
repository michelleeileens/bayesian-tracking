# Project 3: Task Answers

## Task 1.2: Particle Count Tuning
**Answer: 75 particles**

With max_sensor_range=400 and sensor_noise_std=2.0, the lowest reliable particle count is **75 particles**.

Configuration used:
- Number of particles: 75
- Max sensor range: 400
- Sensor noise std: 2.0
- Gaussian kernel std: 50 (for weight computation)

The plot is saved as: `plots/pf_75_std50.png`

Note: Video recording requires GUI access. In a headless environment, use the GUI manually with:
```bash
python3 gui.py --num_particles 75 --max_sensor_range 400 --sensor_noise_std 2.0
```

## Task 1.3: Characterization of Accuracy and Efficiency

### Accuracy vs Sensor Noise
**Relationship**: Inversely proportional - as sensor noise increases, accuracy decreases.
- **Evidence**: Higher sensor noise std means the car's sensor readings are less reliable. This causes particles with incorrect positions to sometimes have readings that accidentally match the noisy evidence, leading to incorrect weight assignments and poorer localization.
- **Quantitative observation**: With sensor_noise_std=2.0, the filter converges well. With higher noise levels, more particles would be needed to maintain the same accuracy.

### Accuracy vs Number of Particles
**Relationship**: Directly proportional (with diminishing returns) - more particles generally improve accuracy.
- **Evidence**: From testing:
  - 50 particles: Poor localization, high error spikes (>1300 units)
  - 60 particles: Moderate localization, some large errors (>1300 units)
  - 75 particles: Good localization, errors mostly <1000 units
  - 100 particles: Better localization, more consistent tracking
- **Explanation**: More particles provide better coverage of the state space, making it more likely that some particles will be near the true position. This improves the accuracy of the weighted average estimate.

### Accuracy vs Max Sensor Range
**Relationship**: Directly proportional (up to a point) - larger sensor range generally improves accuracy.
- **Evidence**: With max_sensor_range=400, the filter can distinguish between different locations based on wall distances up to 400 units away.
- **Explanation**: Larger sensor range provides more discriminative information about position. However, beyond a certain point (when sensors can already see far enough to distinguish all positions), increasing range provides diminishing benefits.
- **Limitation**: If sensor range is too small, many different positions might have identical sensor readings (all maxed out), making localization impossible.

### Efficiency vs Sensor Noise
**Relationship**: Minimal direct impact on time complexity.
- **Evidence**: Sensor noise affects the accuracy of measurements but doesn't change the computational cost of the particle filter algorithm.
- **Indirect effect**: Higher noise may require more particles to maintain accuracy, which would increase computation time.

### Efficiency vs Number of Particles
**Relationship**: Linear - time complexity is O(n) where n is the number of particles.
- **Evidence**: Each iteration of the particle filter processes each particle exactly once (transition, weight computation, resampling). Doubling the particle count approximately doubles the runtime.
- **Observation**: The particle filter performs 4 main operations per particle per timestep:
  1. Transition sampling
  2. Sensor reading computation
  3. Weight computation
  4. Resampling
  All of these scale linearly with particle count.

### Efficiency vs Max Sensor Range
**Relationship**: Minimal to slight impact on time complexity.
- **Evidence**: Max sensor range affects the computation of sensor readings (ray casting in the occupancy grid), but this is a relatively small part of the overall computation.
- **Note**: The sensor reading computation involves checking grid cells up to the max range, so very large ranges could slightly increase computation time, but this is implementation-dependent.

## Task 1.4: State Transition Model Assumptions

### Assumptions Made:
1. **Gaussian noise in position**: We assume that errors in position follow a Gaussian distribution with mean 0 and some standard deviation (std_pos=1.0 in our implementation).

2. **Gaussian noise in orientation**: We assume that errors in orientation also follow a Gaussian distribution (std_orient=0.01 in our implementation).

3. **Deterministic dynamics with additive noise**: We assume the car moves according to deterministic physics (rotate by delta_angle, move forward by speed * time), then add Gaussian noise.

4. **Independence of noise across timesteps**: We assume noise at time t is independent of noise at time t-1.

5. **Known control inputs**: We assume delta_angle and speed are known exactly (no control noise).

### How Well These Match Reality:
- **Reasonably good for small perturbations**: Gaussian noise is a good approximation for many real-world error sources (sensor errors, small environmental variations).

- **May not capture outliers**: Real dynamics might have occasional large errors (tire slipping, hitting bumps) that are poorly modeled by Gaussian distributions. Heavy-tailed distributions (like Cauchy) might be more appropriate for modeling outliers.

- **Systematic errors not modeled**: Real cars might have systematic biases (e.g., slightly pulling to one side) that aren't captured by zero-mean Gaussian noise.

### Performance Impact:
- **Positive impact**: When the true dynamics approximately match our assumptions (smooth driving with small random perturbations), the particle filter performs very well.

- **Negative impact**: When there are large unexpected movements or systematic biases, particles may not predict the true position well, leading to:
  - Slower convergence after the initial random initialization
  - Tracking loss during sharp turns or sudden movements
  - Higher errors when the car behaves unpredictably

- **Severity**: Moderate. The particle filter is somewhat robust to model mismatch because the resampling step can recover from errors as long as some particles remain near the true position. However, severe model mismatch can cause complete tracking failure.

## Task 1.5: Failure Cases for Particle Filter

### Case 1: Symmetrical Environments
**Description**: The particle filter fails when the car is in a location that is symmetric or very similar to other locations on the track.

**Why it happens**: If two positions have identical or very similar sensor readings (e.g., two straight sections of track with similar distances to walls), particles at both locations will receive similar weights. The filter cannot distinguish between these positions based on sensor evidence alone.

**Example**: On this racetrack, the long straight sections on opposite sides of the track might produce similar sensor readings, causing ambiguity.

### Case 2: Insufficient Particles
**Description**: With too few particles (e.g., < 50), the filter may fail to localize or lose track of the car.

**Why it happens**: With insufficient particles, there's a high probability that no particles are near the true position, especially after initialization. During resampling, if all particles have near-zero weights, the filter must reinitialize randomly, causing tracking loss.

**Impact**: Manifests as large error spikes (>1000 units) and erratic estimated positions jumping around the map.

### Case 3: Rapid Unexpected Movements
**Description**: If the car makes very sharp turns or sudden speed changes that are much larger than the expected noise level, the filter can lose track.

**Why it happens**: The transition model predicts where particles should move based on the control inputs plus small noise. If the true movement is much larger than predicted (e.g., due to collision, wheel slip, or very aggressive driving), all particles may move away from the true position.

**Recovery**: The filter may eventually relocate the car, but this can take many timesteps.

### Case 4: Sensor Maxing Out
**Description**: When the car is very far from all walls (e.g., in a large open area), sensors may max out at their maximum range, providing no discriminative information.

**Why it happens**: If all sensor readings are at max_sensor_range (400 in our case) for a large region of the map, particles anywhere in that region will have identical sensor readings and thus identical weights. The filter loses the ability to localize within that region.

**Note**: This racetrack doesn't have very large open areas, so this is less of an issue here.

### Case 5: Incorrect Gaussian Kernel Std
**Description**: If the std parameter for the Gaussian kernel in weight computation is set poorly, the filter fails to localize.

**Why it happens**:
- If std is too large (e.g., 500), even particles very far from the true position receive significant weight, preventing convergence.
- If std is too small (e.g., 1), particles must have nearly perfect sensor reading matches to receive any weight, which is too restrictive given sensor noise.

**Solution**: Tuning std to an appropriate value (we used 50) is critical for performance.
