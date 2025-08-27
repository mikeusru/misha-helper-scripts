#!/bin/bash

# mermaid_to_png.sh - Convert Mermaid diagrams in markdown to PNG images
# Usage: ./mermaid_to_png.sh <input_file.md>

set -e  # Exit on any error

# Check if input file is provided
if [ $# -ne 1 ]; then
    echo "Usage: $0 <input_file.md>"
    echo "Example: $0 mcp_plan.md"
    exit 1
fi

INPUT_FILE="$1"
INPUT_DIR=$(dirname "$INPUT_FILE")
BASE_NAME=$(basename "$INPUT_FILE" .md)
OUTPUT_FILE="${INPUT_DIR}/${BASE_NAME}_with_images.md"
IMAGES_DIR="${INPUT_DIR}/images"

# Check if input file exists
if [ ! -f "$INPUT_FILE" ]; then
    echo "Error: Input file '$INPUT_FILE' not found!"
    exit 1
fi

# Check if mermaid-cli is installed
if ! command -v mmdc &> /dev/null; then
    echo "Error: mermaid-cli (mmdc) is not installed. Install with: npm install -g @mermaid-js/mermaid-cli"
    exit 1
fi

echo "Converting Mermaid diagrams in '$INPUT_FILE' to PNG images..."

# Create images directory
mkdir -p "$IMAGES_DIR"

# Extract and render Mermaid diagrams
echo "Extracting and rendering Mermaid diagrams..."
mmdc -i "$INPUT_FILE" -o "${IMAGES_DIR}/${BASE_NAME}_diagram.png" --backgroundColor white --width 1200 --height 800

# Create output markdown file with image references
echo "Creating markdown file with image references..."
cp "$INPUT_FILE" "$OUTPUT_FILE"

# Replace Mermaid code blocks with image references
echo "Replacing Mermaid blocks with image references..."

# Create a temporary script to replace mermaid blocks
cat > replace_mermaid.awk << 'EOF'
BEGIN { 
    in_mermaid = 0
    diagram_count = 1
    base_name = ENVIRON["BASE_NAME"]
}
/^```mermaid/ { 
    in_mermaid = 1
    printf "![Diagram %d](images/%s_diagram-%d.png)\n", diagram_count, base_name, diagram_count
    diagram_count++
    next
}
/^```/ && in_mermaid { 
    in_mermaid = 0
    next
}
!in_mermaid { print }
EOF

# Apply the replacement
BASE_NAME="$BASE_NAME" awk -f replace_mermaid.awk "$INPUT_FILE" > "$OUTPUT_FILE"

# Clean up temporary script
rm replace_mermaid.awk

echo "✅ Conversion complete!"
echo "📄 Output file: $OUTPUT_FILE"
echo "🖼️  Images saved in: $IMAGES_DIR/"
echo "📊 Generated $(ls ${IMAGES_DIR}/${BASE_NAME}_diagram*.png 2>/dev/null | wc -l) diagram(s)"
