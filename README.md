# Bayesian Tracking System

Implementation of probabilistic tracking algorithms including Particle Filters and Kalman Filters for state estimation and object tracking.

## Overview

This project implements advanced filtering algorithms used in robotics, autonomous vehicles, and tracking systems. It demonstrates Bayesian inference techniques for estimating hidden states from noisy observations.

## Algorithms Implemented

### Particle Filter
- Sequential Monte Carlo method for non-linear, non-Gaussian state estimation
- Resampling strategies to prevent particle degeneracy
- Handles multi-modal distributions

### Kalman Filter
- Optimal linear estimator for Gaussian systems
- Prediction and update steps
- Covariance tracking for uncertainty estimation

### Bayesian Networks
- Probabilistic graphical models
- Inference algorithms for belief propagation

## Features

- Racetrack environment simulation
- Real-time visualization of particle distributions
- Performance comparison between filtering methods
- Configurable noise parameters and motion models

## Tech Stack

- **Language:** Python
- **Libraries:** NumPy, Matplotlib
- **Concepts:** Probabilistic robotics, State estimation, Monte Carlo methods

## Project Structure

```
bayesian-tracking/
├── src/
│   ├── particle_filter.py    # Particle filter implementation
│   ├── kalman_filter.py      # Kalman filter implementation
│   └── environment.py        # Simulation environment
├── layouts/                   # Track configurations
└── visualizations/           # Generated plots
```

## Usage

```bash
python src/main.py
```

## Applications

These algorithms are fundamental to:
- Robot localization (SLAM)
- Autonomous vehicle navigation
- Object tracking in computer vision
- Financial time series prediction
- Signal processing
