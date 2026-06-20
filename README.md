# Spectral Topology Engine

Detect structural holes, hidden dependencies, and missing links in directed networks using eigenvalue decomposition.

## How It Works

The combined matrix **C = A + αS** merges the explicit adjacency structure with metadata similarity. **Negative eigenvalues** of C reveal topological gaps — locations where edges should exist to maintain structural cohesion but are absent from the observed network.

## Quick Start

```python
from topology_engine import quick_analyze

# From edge list: (source, target, weight)
report = quick_analyze([(0,1,1.0), (1,2,1.0), (2,0,1.0)], n_nodes=3, alpha=0.3)
print(report.summary())
```

## Use Cases

- **Microservice dependency analysis** — Find unmonitored API endpoints
- **Document citation forensics** — Predict where classified documents must exist
- **Supply chain auditing** — Detect hidden vulnerabilities
- **Blockchain analysis** — Identify shadow wallets

## Install

```bash
pip install numpy scipy pytest
```

## License

MIT
