# What two fixed snapshots reveal

The [sister proof and finite checks](https://github.com/GoGoKo699/Two-Snapshot-Hamiltonian-Learning/blob/3132afc63971704b004031ee1e3529a2700dba49/science/fixed_patch.md) concern a smaller measurement interface than [the model here](model.md). Both settings run the same unknown prefix. The later setting continues for one calibrated gap $`g`$, and the data retain Pauli parities on a fixed observed patch $`R`$. The result depends on whether the late evolution acts entirely within $`R`$.

## When the late dynamics stay on the patch

Trusted endpoint Pauli controls and signed parity averages give transfer records with the same fixed positive preparation and readout gains $`D_s`$ and $`D_m`$. On the traceless Pauli coordinates of $`R`$, let $`A`$ be the observed block of the prefix transfer matrix and $`T`$ the late generator. When $`A`$ is invertible and the late generator is supported on $`R`$, the records and their classical quotient satisfy

```math
B_0=D_m A D_s,\qquad B_1=D_m e^{gT}A D_s,\qquad
B_1B_0^{-1}=D_m e^{gT}D_m^{-1}.
```

At a sufficiently short calibrated gap, taking the matrix logarithm and dividing by $`g`$ gives $`K=D_m T D_m^{-1}`$. Our [reciprocal estimator](estimator.md) can use $`K_{QP}`$ and $`K_{PQ}`$ directly. The gain multiplying one entry is the inverse of the gain multiplying the other. This applies the same signal-dependent ambiguity bound to two fixed forward settings without a separate zero-time preparation and readout baseline.

A shared unitary prefix can also provide information about the gain ratios. In the absence of leakage, undoing the preparation gains makes the rows of the early record orthogonal. With a certified leakage bound $`\lambda`$, their Gram matrix departs from the leak-free expression by order $`\lambda^2`$. The sister proof estimates relative readout gains by fitting those orthogonality relations and testing the conditioning from the early snapshot. This gives a separate calibration route when the measured mixing is strong enough.

## When the late dynamics cross the patch boundary

Take $`R=\{1,2\}`$ and leave site $`3`$ unobserved. Use the same unitary prefix in both models, with mixing on $`R`$ followed by a boundary pulse proportional to $`X_2Z_3`$. In one late model, the canonical coefficient of $`Z_2`$ is $`\kappa`$. In the other it is zero. The models have the same diagonal rates $`\Gamma>|\kappa|`$ on the dissipative labels $`Z_3`$ and $`Z_2Z_3`$. An imaginary cross coefficient $`i\kappa`$ in the second model implements the same coherent response on states block diagonal in the $`Z_3`$ basis.

The common prefix and both late generators preserve the diagonal and off-diagonal spectator sectors. Tracing out site $`3`$ discards the off-diagonal sector. The two physical models therefore give identical patch outcome distributions at both timings for every gap and even with ideal endpoint calibration. The coherent response visible on $`R`$ cannot determine which model contains the global canonical $`Z_2`$ interaction.

This example gives an operational counterpart to the [exterior shift in a local derivative](local_reconstruction.md#2-what-a-local-region-actually-reveals). Our [support reconstruction](local_reconstruction.md#3-a-support-formula-using-only-allowed-patches) uses data from the additional allowed supports to subtract those shifts. The [full-register SPAM gauge lower bound](lower_bound.md) concerns a separate ambiguity under broader control sequences with all final bits available.
