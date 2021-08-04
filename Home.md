**simrx** is an HPC (High Performance Computing) X-ray projection simulator based on **PENELOPE**, a particle simulator developed at the University of Barcelona. It was originally implemented in Fortran, and I extended it with a detector to capture images, i.e., image formation, and a C++ module using MPI in order to execute it in a cluster of CPUs.

The first version was intended to produce only one projection, just one image. Now, it is able to produce multiple images at different angles so that they can be used later to feed them into an algorithm for volumetric reconstruction of the sample, also know as tomography or CT-scans.

Below there is an example of an experiment with 4 projections of a cube filled with water, and a silicon cylinder inside. The simulation took 10^8 X-ray photons (monochromatic photons) with 50 KeV of energy. The geometry of the X-ray beam is conical.


