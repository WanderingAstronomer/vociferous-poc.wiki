# This CHANGELOG.md is built to document all notable changes to the Vociferous Wiki.

## Vociferous Version 3.0.0 - (2026-01-19)

### Changed
- **Wiki Structure**: Reorganized documentation files into a dedicated `wiki/` subdirectory to enable separate tracking of root-level files (e.g., CHANGELOG.md) without them rendering as wiki pages
- **Image Organization**: Moved all screenshots into `wiki/images/` alongside markdown files for cleaner repository structure
- **Screenshots Grid**: Replaced rigid table layout with responsive CSS Grid for "Additional Screenshots" section, improving layout consistency across varying image aspect ratios
- **Image Captions**: Fixed caption rendering by replacing mixed Markdown/HTML syntax (`<sub>**text**</sub>`) with clean `<em>` tags
- **Image Links**: Updated all image references to use correct relative paths (`images/filename.png` instead of `../images/filename.png`)

### Removed
- Root-level wiki documentation files (migrated to `wiki/` directory)

