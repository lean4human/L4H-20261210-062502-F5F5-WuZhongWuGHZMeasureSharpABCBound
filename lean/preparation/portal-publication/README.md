# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Sharp Greenberger–Horne–Zeilinger measure bound on A|BC density products

## Original statement

    For a direction $n\in\mathbb R^3$, let $\sigma_n=n_xX+n_yY+n_zZ$, where $X,Y,Z$ are the Pauli matrices. For a three-qubit density matrix $\rho$, write
    $$
    E_\rho(a,b,c)=\operatorname{Re}\operatorname{Tr}\!\left[(\sigma_a\otimes\sigma_b\otimes\sigma_c)\rho\right].
    $$
    
    Choose an ordered orthonormal pair of directions independently at each site, denoted by $(a_1,a_2)$, $(b_1,b_2)$ and $(c_1,c_2)$. Set
    $$
    \begin{aligned}
    I_\star(\rho) &= E_\rho(a_1,b_1,c_1) - E_\rho(a_1,b_2,c_2)\,E_\rho(a_2,b_1,c_2)\,E_\rho(a_2,b_2,c_1),\\
    E_{\mathrm{GHZ}}(\rho) &= \tfrac12\sup \lvert I_\star(\rho)\rvert.
    \end{aligned}
    $$
    Here the supremum is over all such triples of pairs, and $I_\star(\rho)$ in the display is evaluated at the chosen triple.
    
    Prove that every pair of density matrices $\rho_A,\rho_{BC}$ satisfies
    $$
    E_{\mathrm{GHZ}}(\rho_A\otimes\rho_{BC})\le \tfrac12.
    $$
    and that equality holds for some such pair.

## Source or original work

    Shengjun Wu, Kaichen Zhong, and Jeffery Wu, “A measure for genuine tripartite entanglement,” arXiv:2605.02876v3 (2026). §V.C, Eq. (37), p. 7, the paragraph beginning “Numerically maximising” and explicitly leaving the analytic proof of the exact constant open.

## Definitions and assumptions

    The systems $A,B,C$ are qubits. The factors $\rho_A$ and $\rho_{BC}$ are arbitrary positive semidefinite complex matrices of trace one, of size $2\times 2$ and $4\times 4$ respectively. The state in the bound is their tensor product across the fixed partition $A\mid BC$.
