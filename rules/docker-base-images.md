# Docker Base Images

## Rule

- **Prefer Debian-based images:** When creating new `Dockerfile`s or container configurations, use Debian-based images (e.g., `-slim`, `-bookworm-slim`, or default Debian tags) rather than Alpine (`-alpine`) or other alternative distros.
- **Respect existing repository choices:** If the repository already specifies or uses another base image (such as Alpine, Ubuntu, or Distroless), keep it as-is and do not change it unless explicitly asked.
