---
type: concept
up: "[[YARP-Overview]]"
source: "docs/references/yarp_3.0_tutorial.pdf"
tags: [enumeration, reaction-networks, concept, v3.0]
related: "[[YARP-3.0-Tutorial]]"
---

# Concerted vs Sequential Enumeration

YARP 3.0 offers two product-enumeration modes with different bond semantics; this is the distinction behind the README's `enumeration: mode:` option (e.g. `mode: concerted`). Definitions per the [YARP 3.0 Tutorial](YARP-3.0-Tutorial) draft.

## Concerted enumeration

- A "bond" distinguishes **σ and π** bond types.
- Bonds are broken and formed **instantaneously**, with no time for electrons to redistribute.
- **Only atoms involved in bond breaking** are eligible to participate in bond forming.
- The number of bonds broken **equals** the number formed (the classic break-n/form-n / "bnfn" step).

This is the graphically defined elementary-reaction-step model of the original [YARP](Zhao-Savoie-YARP-2021) and [v2.0](Zhao-Savoie-YARP-v2-2022) papers (b2f2, b3f3, ...).

## Sequential enumeration

- A "bond" is just **connectivity** between two atoms (effectively σ bonds only).
- Bonds are broken, **electrons move in response**, then bonds are formed, and electrons move again.
- **Any atom** in the yarpecule may participate in bond forming, not only atoms involved in bond breaking.
- The number of bonds broken **need not equal** the number formed.

## Why it matters

The two modes explore different regions of reaction space: concerted is tightly constrained (good for the graphically defined model-reaction framework and dataset generation), while sequential is more permissive (broader, allows asymmetric break/form counts and remote bond formation). The choice is a first-class YARP input. Implemented in the `reaction/enum.py` engine (see [Package Architecture](Package-Architecture)).

See also: [YARP 3.0 Tutorial](YARP-3.0-Tutorial), [YARP Overview](YARP-Overview), [Package Architecture](Package-Architecture), [Zhao & Savoie YARP 2021](Zhao-Savoie-YARP-2021)
