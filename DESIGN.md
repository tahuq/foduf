# foduf design notes

These design notes explain why foduf keeps its gps map report sorted, small and free of runtime dependencies.

Goal: gps map for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Metadata can leak location and device details when images are shared, so this case is handled explicitly.
