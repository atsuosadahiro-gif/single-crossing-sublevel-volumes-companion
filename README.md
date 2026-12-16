# Single crossing of sublevel volumes

Computational supplement for **Single crossing of sublevel volumes after infimal projection for every real power above two**

Atsuo Sadahiro · [ORCID 0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426) · v1.0.0

The archive contains the interval bounds for the planar comparison, two computations of the quartic example and exact checks for the Abel integral in Appendix F. The tests use 103,596 parameter boxes and 89,657,280 boundary intervals. The two arithmetic paths share the parameter covers and reductions. At high powers they share the solver, with higher precision on the second run.

## Reproduce the calculations

The archive cited in Section 7 of the paper is **EULER-P4-v1.0.0-SUPPLEMENT.zip**. Its [Zenodo DOI](https://doi.org/10.5281/zenodo.25293572) is 10.5281/zenodo.25293572. Use the named release asset to check the article's SHA-256 digest. The automatic GitHub source archives are packaged differently.

~~~sh
sha256sum -c SHA256SUMS
unzip EULER-P4-v1.0.0-SUPPLEMENT.zip -d p4
cd p4
sha256sum -c SHA256SUMS
python3 -B replay.py --example-only
~~~

The short command verifies Proposition 4. For the full runs, follow the README in the extracted archive. Use x86-64 Linux, Python 3.10 or later and GCC with C++20 support. The Python verification programs require only the standard library.

## Scope and credit

The author initiated and directed this investigation. OpenAI ChatGPT was used extensively for derivations, checks, code and text. The author understands the main conclusions and parts of the proofs and has not reviewed the verification code. The numerical checks do not establish the analytic reductions. No external refereeing or formal verification is claimed.

Copyright © 2026 Atsuo Sadahiro. Code and headers use the [MIT License](https://opensource.org/license/mit). Input data, outputs, checksums and documentation use [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Both license texts are included in the supplement.
