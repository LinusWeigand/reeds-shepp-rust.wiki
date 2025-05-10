# Utilities (`utils.rs`)

The `utils.rs` module provides helper functions and data structures used throughout the path planning library, primarily for geometric and coordinate system operations.

## `Pose`

This struct represents the vehicle's 2D position and orientation.
(Already detailed in [[Core Concepts]], but it's defined in `utils.rs`)

```rust
#[derive(Debug, Clone, Copy)]
pub struct Pose {
    pub x: f64,
    pub y: f64,
    pub theta_degree: f64,
}