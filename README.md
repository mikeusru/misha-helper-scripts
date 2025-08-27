# Helper Scripts

Collection of useful helper scripts for development and automation.

## Installation

To install any script system-wide on macOS:

```bash
# Make the script executable and copy to /usr/local/bin
chmod +x script_name
sudo cp script_name /usr/local/bin/
```

## Scripts

### mermaid2png

Converts Mermaid diagrams in Markdown files to PNG images. Creates a new markdown file with `_with_images` suffix where mermaid code blocks are replaced with image references.

```bash
mermaid2png input_file.md
```

Requires: `npm install -g @mermaid-js/mermaid-cli`
