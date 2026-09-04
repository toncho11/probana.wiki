## Advantages of Probana

### Distinctive Probana features

* **General-purpose p-kit execution:** arbitrary compatible `PCircuit`s defined by `J` and `h` can target the same physical hardware.

* **Physical p-bit banking:** a small number of physical p-bits can execute much larger logical circuits, with snapshot and sequential banking semantics.

* **Direct p-kit integration:** `RealDeviceSolver` and `probana_backend` provide a direct software-to-hardware path and return physical samples in standard p-kit form.

* **Local execution:** coupling updates, probability computation, calibration correction, sampling, and supported annealing schedules run on the board, keeping USB outside the critical loop.

* **Per-device calibration:** each physical p-bit has its own lookup table mapping requested Bernoulli probability `p` to corrected `VBIAS`.

* **Open, reproducible hardware:** Probana aims to provide the full stack—physical circuitry, PCB, firmware, protocol, calibration, solver, and backend—using inexpensive off-the-shelf components.

* **Modular scaling:** additional physical p-bit banks can increase real parallelism without changing the p-kit interface.

* **Future extensibility:** firmware can be replaced and new features can be added once the system is in use, for example new annealing modes, correlation-component execution, alternative update semantics, or new p-kit primitives without changing the physical p-bit hardware.



