# Oso-Aether Fold and Archive Plan

**Status:** Proposed; awaiting Bino's disposition and license confirmation.

## Disposition

The canonical-repository map classifies Oso-Aether as absorbed into Swibe and says to fold its Rust parser/interpreter into Swibe first, then archive this repository. This plan follows that map. The ECC checklist currently says **Keep**, so Bino must resolve that conflict before this plan is treated as approved or the row is completed.

## What to fold into Swibe

At source pin [6e49bbf](https://github.com/cryptonomicsed-byte/Oso-Aether/commit/6e49bbf49b240193a0316c0c7bb994f79e1a0f14):

1. Port the Rust parser and interpreter, retaining the strict `birth`, `think`, and `act` language surface.
2. Use the existing browser WASM bridge as the integration target.
3. Port the parser/interpreter tests and run them in the Swibe workspace. Add integration coverage for the WASM boundary before retiring the source copy.

The README and architecture guide identify the parser, interpreter, and WASM bridge as the language runtime. This is a scoped engine fold, not a wholesale application migration.

## Keep out of the fold for now

- Do not copy the Next.js/Sui/Walrus app shell wholesale; Swibe is the canonical home.
- Hold Sui and Walrus client code and network configuration until the D-65 settlement decision is recorded.
- Do not port code until the license metadata conflict below is resolved.

## License metadata to resolve

The current README says **MIT**, but the repository root has no standalone `LICENSE` file and the ECC license field is unset. This plan records those facts; it does not determine the legal status. Bino should confirm the applicable license and add or correct the repository metadata before code is folded.

## Completion order

1. Bino resolves **Keep** versus **fold into Swibe, then archive**, and confirms the license.
2. The Swibe change lands with the parser/interpreter, WASM integration, and passing tests.
3. An independent reviewer checks the port against the source pin and test evidence.
4. Archive this repository only after the fold is complete; retain this plan and source pin for reference.

This document is a proposal for review. It does not archive the repository, alter ECC checklist status, or authorize a code port.
