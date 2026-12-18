# DTFM
DTFM explores continuous state evolution in heterogeneous molecular spectra through topology-conditioned trajectory flows and structured physiological factorization, revealing directional manifold organization and dependent molecular evidence. 
<img width="1154" height="833" alt="image" src="https://github.com/user-attachments/assets/ea45ca66-a4b3-41ce-9b36-90af9cb3db4d" />

---

Molecular spectral observations capture complex biological and physiological states. Although many of these states exhibit highly similar global spectral patterns, their underlying molecular organization may differ in subtle yet meaningful ways.

A central challenge is to recover representations that reflect not only discriminative spectral features but also the continuous relationships among molecular states and the dependencies between latent molecular factors.

**Directed Trajectory Flow Manifold (DTFM)** approaches this problem from a geometric perspective.

Rather than treating spectral samples as isolated observations, DTFM learns how molecular states are organized along latent manifolds and how structured molecular evidence evolves across related states.

## The DTFM Framework

The proposed framework develops a unified representation learning strategy based on directed latent dynamics and structured factor geometry.

### 1. Continuum Directed Trajectory Flow (CDTF)

CDTF models the continuous organization of molecular states through topology-conditioned trajectory fields.

It transforms local state relationships into directed latent trajectories, allowing the representation to capture progression, differentiation, and branching patterns.

This formulation aims to preserve meaningful state transitions while limiting deviations from the underlying latent manifold.

### 2. Causal Physiological Factorization (CPF)

CPF characterizes molecular evidence through structured latent factors and directed dependencies.

Its recursive transformation provides an evidence-preserving factor representation, supporting the analysis of coordinated molecular responses across spectral regions.

The framework establishes theoretical properties related to invertibility, volume preservation, and differential entropy.

### 3. Context Evidence Manifold Transport (CEMT)

When additional contextual observations are available, CEMT provides a mechanism for incorporating them into the shared factor space.

This extension uses uncertainty-aware evidence integration without replacing the primary trajectory and factor modeling structure.

## Evaluation and Findings

The experimental investigation covers **30,141 Raman spectra from seven heterogeneous cohorts**, representing multiple clinical and experimental settings.

The evaluation focuses on several aspects of structured molecular representation learning:

- Topology-consistent latent state organization.
- Directional trajectory recovery.
- Cross-band molecular factor dependencies.
- Spectral reconstruction under perturbations.
- Representation reliability across heterogeneous cohorts.
- Comparative studies against established sequence and molecular representation models.

## Implementation Release

**Current status: Release preparation**

Implementation files, execution instructions, and experimental configurations will be added to this repository as they become ready for release.

## Data Usage and Access Conditions

DTFM is evaluated using molecular spectral observations collected from multiple clinical and experimental sources.

The underlying datasets have different provenance and access conditions. Some are managed by collaborating institutions, while others originate from previously published research.

Public availability of institutionally controlled data is contingent upon approval from the relevant data custodians.

Materials involving patient information or restricted clinical measurements will not be distributed without appropriate authorization.

The project will document available datasets and permissible access routes as release information becomes available.
