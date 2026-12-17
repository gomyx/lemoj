# lemoj design notes

These design notes explain why lemoj keeps its precision summary report sorted, small and free of runtime dependencies.

Covers precision summary for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Dimensionless ratios still need a stated base to compare, so this case is handled explicitly.
