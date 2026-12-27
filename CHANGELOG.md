# Changelog

## 1.0.2

### Security

- Updated the JSON parser package to System.Text.Json 10.0.16 to address two denial-of-service advisories. [GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg), [GHSA-mr7c-36pq-2g89](https://github.com/advisories/GHSA-mr7c-36pq-2g89)
- Updated the YAML parser package to YamlDotNet 18.1.2 to address a stack exhaustion vulnerability. [GHSA-r5w3-c3gf-w53h](https://github.com/advisories/GHSA-r5w3-c3gf-w53h)
- Raised the minimum build SDK to 10.0.405, which includes the patched .NET 10.0.16 runtime. [.NET 10.0.16 release notes](https://github.com/dotnet/core/blob/main/release-notes/10.0/10.0.16/10.0.16.md)
