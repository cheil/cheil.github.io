---
title: New preprint announcement  
description: "T<sub>c</sub> from real space: first-principles electron–phonon superconductivity in FHI-aims"  
background:  
  img: "../../../assets/theme/images/FHIaims_preprint.png"  
  by: Pedro N. Ferreira  
author: Christoph Heil  
comments: true  
---
We are pleased to announce the submission of our latest preprint to arXiv, titled [*T*<sub>c</sub> from real space: first-principles electron–phonon superconductivity in FHI-aims](https://arxiv.org/abs/2612.37390).

First-principles calculations of phonon-mediated superconductivity are a success story, most visibly in the superhydrides, but almost all of that success concerns crystals with at most a few tens of atoms in the unit cell. The standard recipe, density-functional perturbation theory followed by Wannier interpolation, works beautifully for small, symmetric cells. Many of the superconductors we would most like to understand look very different: high-entropy alloys, defect-rich compounds, surfaces and interfaces, complex intermetallics and molecular crystals all call for hundreds of atoms and offer little or no symmetry. At that size, the number of perturbations, the Wannier functions for hundreds of bands and the storage of the matrix elements all become bottlenecks.

In this preprint we take a different route, in real space, and present the first implementation of superconductivity in the all-electron code [FHI-aims](https://fhi-aims.org). The idea is simple: nudge one atom at a time by a thousandth of an ångström and record how the electrons respond. The forces give the phonons, the changes of the Hamiltonian and overlap matrices give the electron-phonon matrix elements, and so a single set of displaced calculations supplies both ingredients. From these, FHI-aims computes the phonon linewidths, the Eliashberg spectral function α<sup>2</sup>*F*(ω), the coupling constant λ and the McMillan–Allen–Dynes *T*<sub>c</sub> without any data having to leave the code. The spectral function can then be handed to our [IsoME](https://github.com/cheil/IsoME.jl) package to solve the isotropic Migdal–Eliashberg equations. To keep large cells affordable, the displacements are processed one at a time, only electronic states near the Fermi level are kept, and crystal symmetry reduces the number of displaced calculations, for example from 1416 to 191 for the largest system in the paper.

We first put the implementation to the test on elemental niobium, in supercells of up to 216 atoms. For the same phonon wave vectors, λ and the average phonon frequency ω<sub>log</sub> agree with Quantum ESPRESSO to within about 3% and 5%, even though the two codes describe the electrons in entirely different ways. Both reproduce the peak positions of the spectrum extracted from tunneling experiments, and both overestimate the measured *T*<sub>c</sub> of about 9.3 K, with 15.1 K in FHI-aims and 13.7 K in Quantum ESPRESSO. This is expected: niobium hosts spin fluctuations that work against the pairing, and a pure electron-phonon calculation does not contain them.

We then turned to two superconductors whose size had so far kept a first-principles calculation of the coupling out of reach. The first is Mo<sub>8</sub>Ga<sub>41</sub>, an intermetallic cluster compound with 147 atoms in its conventional cell and a *T*<sub>c</sub> of 9.7 K, for which experiments have been interpreted in favor of both weak and strong coupling. Our calculations come down on the strong side, with λ = 1.5 even at the most conservative choice of electronic broadening. Solving the Migdal–Eliashberg equations yields *T*<sub>c</sub> = 8–9 K and a gap ratio 2Δ<sub>0</sub>/*k*<sub>B</sub>*T*<sub>c</sub> ≈ 4.4, well above the weak-coupling BCS value of 3.53 and in very good agreement with muon-spin and heat-capacity measurements.

The second is the organic superconductor κ-(BEDT-TTF)<sub>2</sub>Cu\[N(CN)<sub>2</sub>\]Br, with 236 atoms per cell and a pairing mechanism that has been debated for three decades. We present the first *ab initio* α<sup>2</sup>*F*(ω) of a κ-(BEDT-TTF)<sub>2</sub>*X* salt, and here the answer points the other way. The coupling comes mostly from slow motions of whole molecules against each other, at energies below 12 meV, and it is weak: λ = 0.12–0.19, five to ten times less than would be needed to explain the measured *T*<sub>c</sub> of 11.6 K. Phonons alone would give a *T*<sub>c</sub> below 10 mK. At the level of semilocal density-functional theory, electron-phonon coupling is therefore far too weak to be the source of the pairing, which lends further support to an unconventional mechanism.

Each of these two calculations took about 10,000 core hours, so *T*<sub>c</sub> calculations for cells with hundreds of atoms are now within practical reach. The present version samples phonons at the wave vectors that fit into the simulation cell and treats superconductivity as isotropic; interpolating the coupling and solving the anisotropic Eliashberg equations are natural next steps. The implementation is part of FHI-aims from release 261216 onward. The work was led by Connor L. Box (University of Cambridge) and Pedro N. Ferreira, who contributed equally, together with Eva Kogler from our group and Reinhard J. Maurer (University of Vienna and University of Göttingen).

We're excited to share this work and look forward to the community's feedback!

Check out the preprint [arXiv:2612.37390](https://arxiv.org/abs/2612.37390).

<img src="../../../assets/theme/images/FHIaims_preprint.png" width="1000"/>
