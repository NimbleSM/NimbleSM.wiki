# Test status

Note: S = Serial, P = Parallel / MPI

|               Test               | Serial | ArborX S | ArborX P | Kokkos S | Kokkos P | Trilinos | MPI | Darma | Qthreads |          Comment         |
|:--------------------------------:|:------:|:--------:|:--------:|:--------:|:--------:|:--------:|:---:|:-----:|:--------:|:------------------------:|
| brick_with_fiber_periodic        |    X   |     X    |          |     X    |          |          |     |       |          | Test designed for Serial |
| brick_with_fibers                |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |
| contact_entity_creation          |        |     X    |     X    |     X    |     X    |          |     |       |          | Designed for Kokkos      |
| cylinder_with_hole               |        |          |          |          |          |          |     |       |          | Always fails             |
| notched_plate_native_hypoelastic |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |
| notched_plate_native_neohookean  |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |
| plate_with_hole_rve              |        |          |          |          |          |          |     |       |          |                          |
| quasistatic_tension              |    X   |          |          |          |          |          |     |       |          |                          |
| rigid_body_motion                |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |
| simple_deformation_modes         |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |
| single_elem_complex_displacement |    X   |     X    |          |     X    |          |          |     |       |          | Test designed for Serial |
| tiny_fe_squared                  |        |          |          |          |          |          |     |       |          | Always fails             |
| wave_in_bar                      |    X   |     X    |     X    |     X    |     X    |     X    |  X  |   X   |     X    |                          |