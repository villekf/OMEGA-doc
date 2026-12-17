PET scatter correction
======================

.. contents:: Table of Contents

OMEGA can compute a PET scatter estimate itself, with the single scatter simulation (SSS) algorithm. This page describes how that estimate is computed and how to use it. If instead you already have scatter data from
elsewhere (for example extracted from a GATE simulation) and simply want to apply it, see the scatter correction section of :doc:`corrections` — this page is only about producing the estimate.

The implementation covers single scatter, optionally double scatter, and, whenever the data is TOF data, the time-of-flight aware variants of both.

Overview
--------

The single scatter simulation models the physics directly: it samples scattering points from the attenuation image, and for each point and each detector pair it evaluates the probability that an annihilation somewhere
in the object produced one photon that reached one detector unscattered and a second photon that Compton scattered at that point before reaching the other detector. Summing over all sampled scatter points gives the
expected number of single-scattered coincidences in that line of response (LOR).

The simulation needs two images: the activity distribution and the attenuation map. The attenuation map you provide, but the activity image is itself the thing being reconstructed, so the estimate is computed in an
outer loop: reconstruct, simulate the scatter from that image, rescale it to the measured data, then reconstruct again with the scatter estimate applied. This is repeated ``options.nScatterIter`` times.

The whole simulation runs on the GPU, through the same OpenCL/CUDA/HIP code the projectors use.

Requirements
^^^^^^^^^^^^

The scatter estimation requires all of the following:

* PET data (not CT or SPECT)
* Sinogram data. List-mode and custom detector coordinate reconstructions are not supported
* Implementation 2 (the OpenCL/CUDA/HIP implementation). In Python this is the default
* Attenuation correction enabled, with an attenuation **image** (``options.vaimennus`` or ``options.attenuation_datafile``). The scatter points are sampled from this image, so an attenuation sinogram is not enough
* ``options.Delta_E``, the energy resolution of the detectors. This has no sensible default and has to be set by the user
* A single detector layer. Multi-layer data (``options.nLayers`` > 1) is not supported

If the measured data contains random coincidences, also enable randoms correction (``options.randoms_correction``) with a randoms estimate. The scatter estimate is fitted to the measured data minus the randoms
(see `Tail scaling`_), so without a randoms estimate the randoms would be counted as scatter.

The attenuation image has to be in units of 1/mm and scaled to 511 keV, like everywhere else in OMEGA. Water is about 0.0096 1/mm at 511 keV. This is worth checking: attenuation maps are frequently distributed in
1/cm, and a map that is off by a factor of ten will produce a scatter estimate with the wrong shape, not merely the wrong scale.

How the single scatter simulation works
---------------------------------------

Based on: https://doi.org/10.1109/23.873020 and https://doi.org/10.1088/0031-9155/47/16/310

Scatter points
^^^^^^^^^^^^^^

Scattering points are sampled on a regular grid over the attenuation image, keeping only the points whose attenuation coefficient exceeds ``options.mu_limit``, i.e. the points that actually contain scattering material.
The grid has at most ``options.nbr`` points per dimension, so there are at most ``options.nbr``\ :sup:`3` scatter points. Each point carries the local attenuation coefficient, and represents a volume equal to the total
object volume divided by the number of points.

``options.mu_limit`` defaults to 0.001 1/mm, about a tenth of water at 511 keV. That keeps every tissue, including lung (about a quarter of water), while rejecting air (about 1e-5 1/mm) and low-level noise
in the attenuation image. If your attenuation image is noisy outside the body, set it explicitly.

The points are placed at the centres of the grid cells, so they, and with them the estimate, are fully deterministic and identical in MATLAB/Octave and Python. (With the double scatter simulation the points are
jittered inside their cells, see `Double scatter simulation`_.) The attenuation coefficient of a point is the value of the voxel that contains it.

The single scatter integral
^^^^^^^^^^^^^^^^^^^^^^^^^^^

For a detector pair A and B and a scatter point S, the contribution is built from the following factors:

* the emission line integrals along A–S and S–B, i.e. how much activity lies on each leg
* the attenuation along both legs, at 511 keV on the unscattered leg and at the scattered energy on the other. The attenuation at the scattered energy is obtained by scaling the 511 keV ray sum with the ratio of total
  Klein–Nishina cross sections, so no additional ray tracing is needed
* the Klein–Nishina differential cross section at the scattering angle, which is fixed by the geometry of A, S and B
* the solid angles the two detectors subtend at S, from the crystal face area ``options.cr_p`` × ``options.cr_pz`` and the obliquity of the arriving ray
* the local attenuation coefficient at S and the volume the point represents
* the probability that the scattered photon is accepted by the energy window (see below)

The scattered photon energy follows from the scattering angle as ``E' = 511 / (2 - cos(theta))`` keV.

Detector-driven ray sums
^^^^^^^^^^^^^^^^^^^^^^^^

Evaluating the above for every LOR and every scatter point separately would repeat an enormous amount of ray tracing, because the same scatter-point-to-detector leg appears in a great many LORs. Instead, the emission
and attenuation line integrals are tabulated once per (scatter point, detector) pair and then simply looked up. This is the approach of Werling et al., and it is what makes the simulation affordable: on a typical
cylindrical PET geometry each tabulated ray is reused hundreds of times.

The tables are computed in chunks of scatter points so that they fit in device memory, and the chunk size is chosen automatically.

Coarse LOR sampling
^^^^^^^^^^^^^^^^^^^

The scatter distribution is smooth in the radial direction, so it is not necessary to simulate every radial bin. Only every ``options.coarseness_factor``:th radial bin is simulated and the rest are linearly
interpolated, endpoints included. For single scatter all angles and all sinogram planes are simulated. (The double scatter is simulated on a thinned set of angles and planes, see `Double scatter simulation`_.)
This is the main speed/accuracy trade-off in the algorithm.

Axially, each sinogram plane of a span-compressed sinogram is the **sum** of several ring pairs. The simulation follows that: it evaluates every ring pair belonging to a plane and sums them, rather than simulating one
representative ring pair. This matters for oblique planes, where the ring pairs contributing to a plane can have noticeably different scatter.

Energy window
^^^^^^^^^^^^^

A scattered photon is only detected if its energy falls inside the energy window. The detector energy resolution is modelled as a Gaussian whose FWHM is ``options.Delta_E`` at 511 keV, scaling as the square root of the
energy, and the acceptance probability is the fraction of that Gaussian lying between ``options.E_LLD`` and ``options.E_UHD``. Both discriminator levels are applied, to the unscattered 511 keV photon as well as to the
scattered one.

If your acquisition has no upper discriminator, set ``options.E_UHD`` high enough to be inactive. Leaving out a real upper level will overestimate the scatter, since it admits forward-scattered photons that the scanner
would have rejected.

Optionally the acceptance probability of every photon is also multiplied by an energy-dependent detection efficiency ``(511 / E)^p`` relative to 511 keV, where ``p`` is ``options.sssDetEffExponent``. The default
is 0, i.e. no energy dependence beyond the energy window. The motivation is that the photopeak efficiency of the crystal rises at lower photon energy, and a scattered photon has a lower energy than 511 keV.
On measured Siemens Biograph Vision data of a Derenzo phantom, the RMS difference between the radial profile of the reconstructed image and that of the vendor's reconstruction was 6.2 % with ``p`` = 2 and 4.7 % with
``p`` = 4. The physics of an LSO crystal suggests a value of about 1 to 2, so 4 is an empirical value for that scanner. The best value depends on the detector, which is why the default is 0.

The effect is largest for large objects. On a measured Biograph Vision torso phantom (three hot sources in a cold torso of about 30 cm that fills the axial field of view), the fraction of scatter in the tails was compared with
the target fraction of a joint fit of the trues and scatter models (0.355). The ratio to the target was 1.64 for the single scatter with ``p`` = 2 and 1.38 with ``p`` = 4, 1.39 for single plus double scatter
(``options.nDSSpairs`` = 32) with ``p`` = 2, and 1.17 with the double scatter and ``p`` = 4, which also gave the best joint fit. The default settings are therefore fine for small and medium objects, while for large
bodies the double scatter (``options.useDSS``, ``options.nDSSpairs`` = 32) together with ``options.sssDetEffExponent`` of about 4 is recommended. The remaining excess of about 1.2 is probably third and higher
order scatter or the detector response; activity outside the field of view was ruled out as the cause.

Scatter efficiency
^^^^^^^^^^^^^^^^^^

The simulation produces the scatter distribution without any detector efficiency, while OMEGA's reconstruction model is ``y = n * (A x) + scatter + randoms``, where ``n`` is the normalization that multiplies the
forward projection. To be added to the model as it is, the scatter estimate therefore has to be in measured units, i.e. multiplied by a scatter efficiency. The estimate OMEGA returns is already in measured units, so
``options.normalize_scatter`` is ignored for it (a warning is given if it is set) and the estimate must not be normalized again.

The scatter efficiency is **not** the full per-LOR normalization. It is the normalization averaged over each sinogram plane, i.e. the axial sensitivity only. The radial and angular parts of the normalization
are largely geometric (solid angle, crystal interference, arc effects) and apply to the true coincidences but not to the scatter. In the O-15 Biograph Vision simulation, using the full normalization as the scatter
efficiency made the estimated scatter 27 % larger than the true scatter and the reconstructed region means 8 to 16 % too low (lungs 8 %, body background 10 %, liver 12 %, myocardium 16 %), whereas the plane mean gave
a total 6 % above the true scatter and region means within 6 % of the reference.

Details of the plane mean:

* Entries with a zero or non-finite efficiency (gaps, dead LORs) stay zero. The other entries of a plane are set to the mean over the valid entries of that plane
* With the default ``options.sssRingPairs`` the simulation sums all ring pairs of a span-compressed plane. OMEGA's forward projector, on the other hand, models only one LOR per plane, so the normalization it is
  consistent with carries the number of ring pairs of the plane. The plane mean is therefore divided by that number. Without the division the multiplicity would be counted twice, which in the validation made the
  axial distribution clearly worse (plane nRMS 0.24 instead of 0.095) and biased the region means up to 6 % high. With ``options.sssRingPairs = false`` the plane is simulated as one mean LOR, like the forward
  model, and no division is done
* The efficiency is derived from ``options.normalization`` (prefilled), or from the normalization file of the machine, in the same way the reconstruction uses it, and only if
  ``options.normalization_correction`` is enabled. Without normalization correction the efficiency is 1
* The tail fit is done on the product of the efficiency and the simulated scatter, and the returned estimate is that product multiplied by the fitted scale factor

To use another efficiency, set ``options.sssEfficiency``. It is then used as it is, without the plane mean and without the ring-pair division, and also if normalization correction is off. It can hold either
``NSinos`` values (one per sinogram plane) or at least ``Ndist * Nang * NSinos`` values (one per LOR); any other size is an error.

Tail scaling
^^^^^^^^^^^^

The simulation reproduces the shape of the scatter distribution well, but its absolute magnitude depends on quantities that are not generally known accurately, such as the absolute activity scale of the reconstructed
image. The estimate is therefore fitted to the measured data in the scatter tails: the LORs that miss the object entirely, where the measured signal can only be scatter and randoms.

The tail region is determined from the attenuation image itself. A LOR whose attenuation line integral is at most 1e-3 of the largest line integral is a tail LOR, and a guard band of 4 radial bins around the object
is excluded, so that the object edge does not leak into the fit.

The attenuation image used for the tail mask is not necessarily the one used in the simulation. On PET/CT data the attenuation image contains the patient bed, and every LOR that crosses the bed would count as an
object LOR. That pushes the tail away from the patient by the width of the bed, to LORs where the single scatter is practically zero and the measured signal is dominated by things the simulation does not model. The
fit then over-scales the scatter: with measured Biograph Vision data of a Derenzo phantom the scale was 1.4 to 1.6 times too large, and the fitted scatter fraction 0.51 to 0.61 instead of 0.37. The mask is therefore built from
a version of the attenuation image from which thin structures have been removed by a morphological opening (erosion followed by dilation, with a box of the radius ``options.sssMaskOpening``). The default is 6 mm; 0
switches the opening off, i.e. the mask is built from the full attenuation image. Alternatively, ``options.sssMaskAttenuation`` can hold your own attenuation image for the mask (for example the attenuation map without
the bed, with the same number of voxels as ``options.vaimennus``); it takes precedence over ``options.sssMaskOpening``. Only the tail mask changes: the simulation itself, including the scatter points and the
attenuation along the rays, always uses the full attenuation image. In the measured test the result was the same for opening radii from 3 to 20 mm.

The scale is the least-squares fit of the simulated scatter ``s``, multiplied by the scatter efficiency ``e`` (see `Scatter efficiency`_), to the measured prompts ``p`` minus the randoms estimate ``r`` over the tail bins:

``lambda = sum(e * s * (p - r)) / sum((e * s)^2)``

and the returned estimate is ``lambda * e * s``, in measured units. (Without normalization correction ``e`` = 1.)

``p - r`` is used as it is, without clipping negative values to zero. This matters in practice: tail bins are very sparse (most of them record no counts at all), so with a smooth randoms estimate ``p - r`` is
negative in most bins, and clipping it would bias the scale upward — by about a factor of two in our validation. Without clipping, the fit gives the same result with a smooth randoms estimate as with the exact
randoms. If the tails contain no positive scatter evidence (``lambda`` ≤ 0), OMEGA prints a warning and the scatter estimate is set to zero.

``options.scatterScale`` selects between a single global factor (0, the default) and a separate factor per axial position (1). In the latter, the sinogram planes are grouped by the axial midpoint of their ring
pairs (one group per direct plane, i.e. 2·rings − 1 groups) and fitted separately. To keep this stable, a group with fewer than 20 prompts in its tail uses the global factor, every factor is limited to 0.25–4 times the
global one, and the factors are smoothed across neighbouring groups. The per-plane mode can follow the axial variation of the scatter (for example scatter from activity just outside the axial FOV), but it is noisier;
use it only with enough counts.

.. note::

	Tail-fitted scales tend to be slightly too high. The tails contain a small number of true coincidences mispositioned by scatter inside the detectors, and far from the object multiple scatter, which the
	simulation does not model, makes up a growing share of the scatter. In a GATE simulation of an XCAT abdomen in a Philips Vereos, the fitted estimate exceeded the true scatter by about 6 %, at all count levels
	tested and regardless of whether exact or smooth randoms were used. Widening the guard band does not help, because the mispositioned true coincidences are spread over the whole tail.

The outer iteration
^^^^^^^^^^^^^^^^^^^

The scatter depends on the activity image, which depends on the scatter correction. ``options.nScatterIter`` controls how many times this loop is run. The first iteration reconstructs without any scatter correction,
estimates the scatter from that image and rescales it; each subsequent iteration reconstructs with the previous estimate applied and re-estimates. Two iterations are usually enough; the estimate changes very little
after that.

Note that this means the total reconstruction time is roughly ``options.nScatterIter`` + 1 times a single reconstruction, plus the simulations themselves.

Double scatter simulation
-------------------------

Based on: https://doi.org/10.1109/TRPMS.2020.2990335

Single scatter accounts for most, but not all, of the scattered coincidences. In objects with substantial attenuation the doubly scattered fraction is not negligible, and it is distributed more widely than the single
scatter, so its absence shows up mainly as a deficit in the far tails of the sinogram. The optional double scatter simulation (DSS) adds the second order term.

Enable it with ``options.useDSS = true``. It is off by default; its cost is discussed under `Thinning the double scatter`_.

DSS considers pairs of scatter points S1 and S2 and adds three contributions:

* **R11** — the annihilation happens on the D1–S1 line; one photon reaches detector D1 directly while the other scatters at S1, travels to S2, scatters again, and reaches D2
* **R22** — the mirror image of R11, with the roles of the two detectors exchanged
* **R12** — the annihilation happens on the S1–S2 line and each of the two photons scatters exactly once, one at S1 on its way to D1 and the other at S2 on its way to D2

Everything that depends on a single (scatter point, detector) leg is tabulated once per leg, as in the single scatter; the only genuinely new quantities are the attenuation and emission integrals **between** the two
scatter points, which are tabulated separately.

Pairing every scatter point with every other would be quadratic and is unnecessary, since the double scatter distribution is very smooth. Instead a fixed set of pairs is sampled over all the scatter points. With N
scatter points and M = ``options.nDSSpairs``, partner k = 1…M of point i is point i + k·floor(N/(M + 1)) of the (deterministically shuffled) point list, and the pair exists only if that index is below N. Because only
such forward partners are used, about half of the N·M indices are valid pairs: ``options.nDSSpairs`` = 32 means about 16 pairs per scatter point, each unordered pair is visited once, and the partners are spread
quasi-uniformly through the volume. The shuffle is deterministic, so the result is reproducible and identical in MATLAB/Octave and Python. The pair set does not depend on how the scatter points are split into memory
chunks. Its ray sums are computed once, before the simulation proper, and are held in device memory whole, so a large ``options.nbr`` together with a large ``options.nDSSpairs`` can run out of GPU memory; the error
message then gives the size. Lower either of them in that case.

On a regular grid every vector between two scatter points is a grid vector, so the pair directions are quantised, and the double scatter term then shows an angular pattern that follows the orientation of the grid.
To avoid this, the scatter points are jittered within their grid cells whenever double scatter is enabled (``options.scatterPointJitter``), with a deterministic pseudo-random offset that is again identical in
MATLAB/Octave and Python. With jitter, more partners reduce the remaining sampling noise of the double scatter term. In a GATE simulation of an O-15 cardiac XCAT phantom in a Biograph Vision the sampling noise of the double scatter term
was 3 to 5 % (bin-level nRMS) with ``options.nDSSpairs`` = 32, which is 0.5 to 0.6 % of the total scatter, and about 8 to 11 % with 8. The default is 8; with the thinning described below 32 is affordable and gives a visibly
smoother double scatter estimate.

Close pairs
^^^^^^^^^^^

The 1/R² factor between the two scatter points is singular for points that are close together, so a pair with a small separation is hit by chance only and carries a large weight. Pairs closer than ``options.DSSRs``
are therefore left out of the sampled sum, and their contribution (about 23 % of the double scatter in the validation) is computed analytically instead: for every scatter point the integral over the ball of radius
``options.DSSRs`` around it is evaluated by a deterministic quadrature over the direction of the intermediate photon, with the radial part done in closed form. Everything that varies slowly is taken at the
scatter point itself, but the attenuation inside the ball is kept, using the attenuation coefficient of the point: the R12 term is multiplied by ``h(x) = 2 (1 - exp(-x) (1 + x)) / x²`` and the R11 and R22 terms
carry ``g(y) = (1 - exp(-y)) / y`` inside the angular quadrature, where ``x`` = μ·Rs, μ is the attenuation coefficient at the scatter point, Rs is ``options.DSSRs`` and ``y`` = ρ·``x``, with ρ the ratio of the total Klein–Nishina cross sections at the energy of the intermediate
photon and at 511 keV. Without the attenuation factors the result depended noticeably on the radius: the double scatter changed by +4.8 % when ``options.DSSRs`` was increased from 25 to 40 mm, and with them
by +1.0 %. The attenuation factors lowered the level of the double scatter by 2.4 % at 25 mm.

Thinning the double scatter
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The double scatter is smooth in the sinogram angle and across the planes of a segment, but sharp in the radial direction, and its cost is proportional to the number of valid far pairs times the number of simulated
LORs. It is therefore computed on a thinned set of LORs: every ``options.DSSAngleStep``:th angle (angles 0, s, 2s, … and the last one) and, within every segment of the sinogram, every ``options.DSSPlaneStep``:th plane
(planes 0, s, 2s, … and the last plane of the segment), with all radial bins. The result is expanded to all angles and planes by linear interpolation in angle and plane (axially on per-ring-pair values, since a
plane of a span-compressed sinogram is the sum of its ring pairs) before it is added to the single scatter. The radial dimension is never thinned. The single scatter is always computed on all angles and planes.
The default for both steps is 4; 1 means that every angle or plane is simulated, i.e. no thinning.

In the O-15 Biograph Vision simulation (span 3, 4319 planes, 400 × 380 bins, ``options.nbr`` = 24, ``options.nDSSpairs`` = 32, ``options.DSSRs`` = 25, NVIDIA RTX 4090) the double scatter simulation took 328 s
without thinning, 37 s with the steps 4 and 4 and 18 s with the steps 8 and 8; the single scatter alone takes about 11 s. The thinned double scatter differed from the unthinned one by 0.09 % (steps 4 and 4) and
0.2 % (steps 8 and 8) in bin-level nRMS, to be compared with the 3 to 5 % sampling noise at 32 pairs; the effect on the total scatter estimate was 0.012 % and 0.03 %. With TOF data the thinning works in the same way
(a test with 33 TOF bins and 8 pairs per point took 223 s without thinning and 63 s with the steps 4 and 4).

.. note::

	The cost of the double scatter is proportional to the number of valid far pairs (about ``options.nDSSpairs`` / 2 per scatter point) and to the number of simulated LORs, so ``options.nDSSpairs``,
	``options.nbr`` (through the number of points), ``options.coarseness_factor`` and the two thinning steps all scale it directly. It is worth enabling when you care about the accuracy of the wide scatter tails, and
	worth leaving off otherwise. Whether it improves agreement in practice depends on the object: it always adds counts to the far tails, which helps if the single scatter estimate under-predicts them there and hurts
	if it does not. On measured Siemens Inveon rat data adding the double scatter changed the tail-fitted total by -2.5 % and did not improve the agreement of the radial profile with the vendor's scatter estimate. For large
	bodies, enable it together with ``options.sssDetEffExponent``; see the torso result under `Energy window`_.

Third and higher order scatter is not modelled.

Time of flight
--------------

Based on: https://doi.org/10.1109/TNS.2007.901227

No separate switch is needed. Whenever the data is TOF data (``options.TOF_bins`` > 1, see :doc:`tof`), the TOF-aware variants of the single and double scatter simulations are used automatically, and the resulting
estimate has the same TOF bins as the measurement data.

The reason scatter needs its own TOF treatment is that a scattered coincidence is mispositioned along the LOR. OMEGA expresses the TOF coordinate as a signed position along the LOR, ``D = (l_A - l_B) / 2``, where
``l_A`` and ``l_B`` are the distances the two photons actually travelled. For an unscattered event on a chord of length L with the annihilation at distance u from the first detector, this is just ``u - L/2``. For a
singly scattered event the second photon travels the broken path through the scatter point, so the same expression becomes ``u - P/2``, where P is the total scattered path length. Because P is longer than the chord,
the event is assigned a TOF position it did not come from — and that is exactly the effect a TOF scatter correction has to reproduce. Nothing extra has to be modelled; it falls out of the path lengths.

For double scatter each of the three contributions has its own path length, so each is mispositioned differently. R11 and R22 are displaced towards one detector or the other and populate the outer TOF bins, while R12
straddles the centre. The net result is that the double scatter estimate is broader in TOF than the single scatter, which is the physically expected behaviour.

To make this affordable, the emission along each scatter-point-to-detector ray is tabulated once as a profile along the ray and convolved with the response of a TOF bin, the same exact bin-integrated Gaussian response
that OMEGA's TOF projectors use. The profile is sampled more finely than the TOF bins (at most a quarter of the TOF standard deviation), so the result does not depend on how coarse the TOF bins are. Any number
of TOF bins is supported.

Delayed-coincidence randoms are usually recorded without TOF information. When a non-TOF randoms estimate is used with TOF data, it is spread uniformly over the TOF bins for the tail fit, the same convention as in
the randoms correction itself.

.. note::

	A TOF scatter estimate is ``options.TOF_bins`` times the size of a non-TOF one, since it carries a value for every TOF bin, and the whole estimate is currently held in GPU memory at once. For large sinograms
	(for example span 1 on a long scanner with many TOF bins) this can exceed the GPU memory or the 2\ :sup:`31` element limit of a single array. Use span > 1, fewer radial bins, or fewer TOF bins in that case.

.. note::

	The TOF bins span a finite range of positions along the LOR. Scatter whose implied TOF position falls outside that range has no bin to be placed in and is therefore not represented in the estimate. This affects
	double scatter more than single scatter, because its paths are longer.

Using the scatter correction
----------------------------

Set ``options.computePETScatter`` and the parameters below, then reconstruct as usual. Leave ``options.scatter_correction`` as false: OMEGA enables it itself once the estimate has been computed.

MATLAB/Octave:

.. code-block:: matlab

	options.computePETScatter = true;
	options.nScatterIter = 2;
	options.Delta_E = 0.26 * 511;   % energy resolution FWHM at 511 keV, in keV
	options.E_LLD = 350;
	options.E_UHD = 650;
	options.coarseness_factor = 5;
	options.nbr = 12;
	options.scatterScale = 0;
	% Optional double scatter
	options.useDSS = false;
	options.nDSSpairs = 8;
	options.DSSAngleStep = 4;
	options.DSSPlaneStep = 4;

	[pz, fp] = reconstructions_main(options);

Python:

.. code-block:: python

	options.computePETScatter = True
	options.nScatterIter = 2
	options.Delta_E = 0.26 * 511.   # energy resolution FWHM at 511 keV, in keV
	options.E_LLD = 350.
	options.E_UHD = 650.
	options.coarseness_factor = 5
	options.nbr = 12
	options.scatterScale = 0
	# Optional double scatter
	options.useDSS = False
	options.nDSSpairs = 8
	options.DSSAngleStep = 4
	options.DSSPlaneStep = 4

	pz, fp = reconstructions_main(options)

Complete examples are available as ``PET_main_gateExampleScatter.m`` and ``PET_main_gateTOFExampleScatter.m`` for MATLAB/Octave, and ``gate_PET_scatter.py`` and ``gate_PET_TOF_scatter.py`` for Python.

How the estimate is applied
^^^^^^^^^^^^^^^^^^^^^^^^^^^

The output of the estimation is always the scatter sinogram itself, stored in ``options.ScatterC``. From there it is handled by exactly the same machinery as externally supplied scatter data, so everything in the
scatter correction section of :doc:`corrections` applies: with ``options.corrections_during_reconstruction = true`` it is added to the forward model (ordinary Poisson), otherwise it is used as a precorrection, and
``options.subtract_scatter = false`` makes the correction multiplicative instead.

If you want the scatter sinogram itself rather than a reconstruction, call ``computePETScatterEstimate`` (MATLAB/Octave) or ``omegatomo.reconstruction.scatterSSS.computePETScatterEstimate`` (Python) directly.

.. note::

	Enabling both ``options.scatter_correction`` with your own data and ``options.computePETScatter`` at the same time is not meaningful: the simulated estimate overwrites ``options.ScatterC``. OMEGA warns if both
	are set.

Parameters
----------

The names are the same in MATLAB/Octave and Python unless noted.

``options.computePETScatter`` the master switch. Default false.

``options.nScatterIter`` the number of reconstruct → simulate → rescale rounds. Default 2.

``options.Delta_E`` the FWHM of the detector energy resolution at 511 keV, in keV. **Has no default and must be set.** Note that this is an absolute value in keV, so a scanner quoted as having a 26 % energy resolution
needs ``0.26 * 511``.

``options.E_LLD`` the lower energy discriminator level in keV. Default 350.

``options.E_UHD`` the upper energy discriminator level in keV. Default 650.

``options.coarseness_factor`` only every N:th radial bin is simulated, the rest are interpolated. Default 5.

``options.nbr`` the scatter point grid has at most this many points per dimension, i.e. at most ``nbr``\ :sup:`3` scatter points in total. Default 12.

``options.scatterScale`` the tail scaling method: 0 for one global least-squares factor, 1 for a separate factor per axial (direct) plane, smoothed across planes. Default 0. See `Tail scaling`_.

``options.mu_limit`` the lowest attenuation coefficient, in 1/mm, treated as scattering material. In MATLAB/Octave an empty value, and in Python a value of 0, selects the default of 0.001 1/mm.

``options.useDSS`` enables the double scatter simulation. Default false.

``options.nDSSpairs`` how many partner indices each scatter point is given when ``options.useDSS`` is enabled. About half of them correspond to a valid pair, see `Double scatter simulation`_. Default 8; 32 gives a
smoother double scatter and is affordable with the default thinning.

``options.scatterPointJitter`` whether the scatter points are jittered within their grid cells (deterministically, identical in MATLAB/Octave and Python). Empty (MATLAB/Octave) or ``None`` (Python), the default,
jitters exactly when ``options.useDSS`` is enabled, which removes the grid-aligned angular pattern from the double scatter. An explicit true/false overrides this. For single scatter alone, jitter makes no measurable
difference.

``options.DSSRs`` the scatter point separation, in mm, below which the pairs are left out of the sampled sum and their contribution is computed analytically (including the attenuation inside the ball). Default 25.
See `Close pairs`_.

``options.DSSAngleStep`` and ``options.DSSPlaneStep`` the double scatter is computed on every ``options.DSSAngleStep``:th sinogram angle and every ``options.DSSPlaneStep``:th plane of each segment, and interpolated
in between. 1 means every angle or plane. The radial dimension is never thinned, and the single scatter is always computed on all angles and planes. Default 4 for both. See `Thinning the double scatter`_.

``options.sssMaskOpening`` the radius, in mm, of the morphological opening that removes thin structures such as the patient bed from the attenuation image used for the tail mask. 0 switches it off. Default 6.
See `Tail scaling`_.

``options.sssMaskAttenuation`` an attenuation image used only for the tail mask (for example the attenuation map without the bed), with the same number of voxels as ``options.vaimennus``. Empty (MATLAB/Octave) or
``None`` (Python), the default, derives the mask image from ``options.vaimennus`` with ``options.sssMaskOpening``. If given, it takes precedence over ``options.sssMaskOpening``.

``options.sssDetEffExponent`` the exponent ``p`` of the energy-dependent detection efficiency ``(511 / E)^p`` that multiplies the energy-window acceptance of every photon. Default 0, i.e. off. See `Energy window`_.

``options.sssEfficiency`` the scatter efficiency, overriding the default plane mean of the normalization. Either ``NSinos`` values (one per sinogram plane) or at least ``Ndist * Nang * NSinos`` values (one per
LOR), used as given. Empty (MATLAB/Octave) or ``None`` (Python), the default, uses the plane mean of the normalization divided by the number of ring pairs of the plane (1 if normalization correction is off). See
`Scatter efficiency`_.

``options.sssRingPairs`` whether a plane of a span-compressed sinogram is simulated as the sum of its ring pairs (true) or as one mean LOR (false). This option is not listed among the defaults; if it is absent it is
true. Set it to false only for data whose plane order differs from OMEGA's own (for example sinograms binned by a vendor's software), where the ring-pair check would otherwise stop with an error.

Performance
-----------

The dominant cost is the combine step, which scales with the number of simulated LORs times the number of scatter points. In practice:

* ``options.coarseness_factor`` is the cheapest knob. The cost is inversely proportional to it, and because the radial profile of the scatter is smooth, values around 5 to 10 lose very little. Note that the
  interpolation is endpoint-inclusive, so the last radial bin is always simulated rather than extrapolated
* ``options.nbr`` costs proportionally to the number of points actually inside the object, which is usually well below ``nbr``\ :sup:`3`. Too few points makes the estimate visibly noisy
* ``options.nScatterIter`` multiplies the number of reconstructions, not just simulations, so it is usually the most expensive parameter
* ``options.useDSS`` adds a cost proportional to the number of valid far pairs (about ``options.nDSSpairs`` / 2 per scatter point) times the number of simulated LORs. The default thinning (``options.DSSAngleStep`` and
  ``options.DSSPlaneStep`` = 4) cuts the simulated LORs of the double scatter to a small fraction (6.6 % of the coarse LORs in the O-15 Biograph Vision example, 1.8 % with the steps 8 and 8)
* TOF multiplies the size of the output, and adds a modest amount of work per LOR

Limitations
-----------

* Only scatter from within the field of view is modelled, since the scatter points come from the attenuation image. Activity and scattering material outside the FOV are not represented. The tail fit compensates
  for most of this in the overall scale, but the axially outermost planes, nearest to the activity outside the FOV, are underestimated (by about 8 % in our validation). ``options.scatterScale = 1`` reduces this
  when there are enough counts
* Single and, optionally, double scatter are modelled. Third and higher orders, and Rayleigh scatter, are not
* Sinogram PET data only: list-mode and custom detector coordinate reconstructions are not supported
* Implementation 2 only
* Single-layer detectors only (``options.nLayers`` = 1)
* Detector scatter is not modelled, only scatter in the object
* On measured data (Biograph Vision phantoms, Inveon rat) the far tails of the sinogram are flatter than the simulated scatter: the data are above the estimate further out from the object. The tail fit is done where
  the data are, so the scale is right there, but the distribution in the object is then somewhat too peaked. In the Inveon data the measured tail was 25 % above the estimate 21 to 40 bins from the object
* In the O-15 simulation the double scatter level was 3 to 6 % below the true double scatter (97 % with ``options.nbr`` = 32 and 94 % with 24)
* The full TOF estimate is held in GPU memory at once (see `Time of flight`_)
* For custom reconstructions built directly on the projector operators, the scatter estimate is not applied automatically; as with the other corrections, this has to be handled by the user

Evaluating the correction
^^^^^^^^^^^^^^^^^^^^^^^^^

If you evaluate the scatter correction against a simulation in which the true scatter is known, compare against a reconstruction that uses a *smooth* version of the true scatter, not the noisy simulated scatter
sinogram itself. Using the noisy true scatter as the correction cancels the scatter's Poisson noise bin by bin, which no estimate can do. With any smooth estimate, even a perfect one, the noise stays in the data,
and with the non-negativity of OSEM-type algorithms this raises the values in cold regions. In our validation the lungs came out about 17 % higher than with the noisy true scatter, both with the smoothed true
scatter and with the simulated estimate — so this is a property of the reconstruction, not an error of the scatter estimate.

References
----------

Single scatter simulation: https://doi.org/10.1109/23.873020

Fast detector-driven implementation: https://doi.org/10.1088/0031-9155/47/16/310

Double scatter simulation: https://doi.org/10.1109/TRPMS.2020.2990335

Time-of-flight single scatter simulation: https://doi.org/10.1109/TNS.2007.901227
