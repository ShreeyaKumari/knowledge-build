# Do We Still Need SBOMs in the Age of AI?

- **Date:** 2026-12-04
- **Speaker:** Shreeya S Kumari

## Summary

An introduction to Software Bill of Materials (SBOMs): what they are, where the idea came from, how they are generated and used, how they differ from lockfiles, and whether AI-assisted repository audits make them unnecessary.

## Key takeaways

- An SBOM is a structured inventory of the components in a release. It is the list, not the vulnerability scanner.
- Keeping an inventory per release lets you check past releases against a newly disclosed vulnerability without rebuilding history.
- Lockfiles cover much of the same ground internally; an SBOM is a standardized, shareable record tied to one release.
- AI is good at reasoning and analysis; an SBOM is a stored record. They complement each other.

## Files

- `slides.pptx` – slides

## References

- SPDX (Linux Foundation, ISO/IEC 5962), CycloneDX (OWASP, ECMA-424)
- US Executive Order 14028; NTIA minimum elements for an SBOM
- Open-source tools: Syft (generate SBOMs), Grype (scan for known vulnerabilities)
