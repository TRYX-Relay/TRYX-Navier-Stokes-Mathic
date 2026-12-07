# Submitted scalar statements and analytic scope

This account governs the repaired v7.2 submission description. The locked MATHIC score and ANEA publication are preserved source documents, not rewritten by this repair. The selected declarations partially adapt the score; they do not certify its analytic interpretation or the separate ANEA paper.

| Selected statement | What Lean proves | Additional interpretation not proved |
|---|---|---|
| `theta_identity` | `(max Sigma 0 / M) * M = max Sigma 0` for `M != 0` | Nonnegativity of the quotient requires `M > 0`; identification of M with a fluid integral is absent. |
| `theta_factorization` | Quotient cancellation for nonzero T and M | Positive-fraction semantics and identification of T and M with analytic quantities are absent. |
| `r2_conditional_bridge` | Given E >= 0, an assumed Young estimate, depletion `Theta^4 * E^2 <= K`, and a nonnegative coefficient, substitutes K to obtain `Sigma <= a*nu*D + C*E`, where `C = 27*Cstar^4*K/(256*(a*nu)^3)` | It does not derive the Young estimate or constrain a to the UAC coefficient. Lean division is totalized, including at a*nu = 0. Ordinary analytic use requires a nonzero denominator, normally a > 0 and nu > 0. |
| `uniform_action_control_to_sigma` | Algebraic subtraction under the assumed UAC inequality and signed decomposition | Establishment of UAC for a fluid solution. |
| `uac_to_differential_inequality` | Algebraic consequence of an assumed balance and assumed Sigma bound | Construction of an evolving fluid solution, estimates valid across scales, or global regularity. |

To specialize the R2 scalar conclusion to a coefficient `(1-epsilon)*nu`, one must separately supply a = 1-epsilon (or an appropriate domination relation with sign assumptions), alongside the analytic sign/domain hypotheses and the Young estimate. These are not consequences supplied by the selected theorem. In particular, choosing a = 2 and epsilon = 1/2 cannot justify the advertised UAC bound. At a = 0, the Lean coefficient is zero by totalized division; this is not an ordinary division formula with a defined reciprocal.

The selected fixture verifies one exact numerical equality. Earlier v6 accounting and atomic-remainder formalizations are documented in `publications/navier-stokes-v6/MANUSCRIPT.md`; these are antecedents, not new v7.2 contributions.

Palomar's automated research-interest objection remains unresolved. This narrower account repairs statement alignment but does not make the elementary selected statements a novel research contribution. No proof of the Navier–Stokes regularity problem is claimed.
