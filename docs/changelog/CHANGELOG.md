# Changelog

## 2026-12-05

### Changed

- **FastMCP 3.2.0.** Runtime pin is `fastmcp>=3.2.0,<4`. That closes the Windows `fastmcp install` command injection and the OAuth proxy consent gap, and drops `diskcache` (pickle cache, no patched release). Rebuild the image.

## 2026-08-26

### Added

- Initial **telegram-mcp** FastMCP tool-server (send message, get updates).
- Studio vault inject via ADR-0070 tokens `telegram-mcp` / `telegram`.
