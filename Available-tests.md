# Test status

|               Test               | Serial | ArborX | Kokkos | Trilinos | MPI | Darma | Qthreads |             Comment             |
|:--------------------------------:|:------:|:------:|:------:|:--------:|:---:|:-----:|:--------:|:-------------------------------:|
| brick_with_fiber_periodic        |    X   |        |        |          |     |       |          | Works only with ranks=1         |
| brick_with_fibers                |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |
| contact_entity_creation          |        |    X   |    X   |          |     |       |          | Fails except with Kokkos/ArborX |
| cylinder_with_hole               |        |        |        |          |     |       |          | RVE, Always fails                    |
| notched_plate_native_hypoelastic |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |
| notched_plate_native_neohookean  |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |
| plate_with_hole_rve              |        |        |        |          |     |       |          |                                 |
| quasistatic_tension              |    X   |        |        |          |     |       |          |                                 |
| rigid_body_motion                |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |
| simple_deformation_modes         |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |
| single_elem_complex_displacement |    X   |        |        |          |     |       |          | Works only with ranks=1         |
| tiny_fe_squared                  |        |        |        |          |     |       |          | RVE, Always fails                    |
| uq_notch                         |    ?   |        |        |          |     |       |          | UQ, optional. Only included in Serial. Fails. |
| uq_wave_in_bar                   |    ?   |        |        |          |     |       |          | UQ. optional. Only included in Serial. Fails. |
| wave_in_bar                      |    X   |    X   |    X   |     X    |  X  |   X   |     X    |                                 |