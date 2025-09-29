# Star Wars Scoundrel: Print-and-Play Materials

This directory contains markdown files optimized for conversion to PDF format for viewing on the Onyx Boox Note Air 2 (10.3" E-ink display).

## Files for PDF Conversion

### Core Reference Materials
- **quick-reference-boox.md** - Essential rules and tables for gameplay
- **campaign-log-boox.md** - Campaign progress tracking across multiple sessions
- **run-tracker-boox.md** - Detailed individual run tracking (optional)

### PDF Export Settings for Onyx Boox Note Air 2

#### Recommended PDF Settings
- **Page Size**: Custom (10.3" display optimized)
- **Orientation**: Portrait
- **Margins**: Minimal (0.5" or less)
- **Font Size**: 12-14pt for body text, 16-18pt for headers
- **Line Spacing**: 1.2-1.4 for readability on E-ink

#### Markdown to PDF Tools
1. **Pandoc** (recommended):
   ```bash
   pandoc quick-reference-boox.md -o quick-reference-boox.pdf --pdf-engine=wkhtmltopdf
   ```

2. **Typora**: Export > PDF with custom CSS for optimal spacing

3. **VS Code with Markdown PDF Extension**: Configure for custom page size

#### E-ink Optimization Tips
- **High Contrast**: Black text on white background
- **Clear Typography**: Sans-serif fonts work well on E-ink
- **Minimal Graphics**: Text-based tables and lists for best rendering
- **Page Breaks**: Logical sections for easy navigation

## Usage Workflow

### Required Physical Components
- Disney Parks Sabacc deck (62 cards)
- Two 6-sided dice
- Onyx Boox Note Air 2 loaded with PDF reference materials

### Digital Setup
1. Convert markdown files to PDF
2. Transfer PDFs to Onyx Boox device
3. Use device annotation features for tracking during play

### Recommended PDF Organization on Device
- **Folder**: "Star Wars Scoundrel"
  - quick-reference-boox.pdf (always open)
  - campaign-log-boox.pdf (for campaign tracking)
  - run-tracker-boox.pdf (for detailed sessions)

## File Descriptions

### quick-reference-boox.md
Essential gameplay information in a compact format:
- Card resolution rules
- Dice condition effects
- Upgrade system overview
- Sector location table
- Turn sequence reminder
- Strategy tips

**Best for**: Always-available reference during play

### campaign-log-boox.md
Campaign progression tracking:
- Credit accumulation toward Falcon goal
- Multiple campaign tracking sections
- Upgrade inventory management
- Milestone achievements
- Strategy notes section

**Best for**: Long-term progress tracking across gaming sessions

### run-tracker-boox.md
Detailed individual run documentation:
- Sector-by-sector card resolution
- Health and damage tracking
- Upgrade usage recording
- Post-run analysis
- Performance metrics

**Best for**: Detailed analysis and playtesting documentation

## Alternative Formats

### For Standard PDF Readers
All markdown files can be converted for standard tablets/computers:
- Standard 8.5" x 11" page size
- Conventional margins
- Print-friendly formatting

### For Mobile Devices
Responsive web versions can be created from the same markdown source for smartphone reference during play.

### For Print-and-Play
Physical printing options:
- Letter-size printouts
- Card-stock for durability
- Lamination for reusable tracking sheets

## Customization Notes

### Personal Modifications
The markdown format allows easy customization:
- Add house rules sections
- Modify tracking layouts
- Include personal strategy notes
- Create campaign-specific variants

### Version Control
Keep multiple versions for different play styles:
- quick-reference-simplified.md (minimal rules)
- campaign-log-extended.md (detailed tracking)
- run-tracker-basic.md (streamlined recording)

## Technical Specifications

### Onyx Boox Note Air 2 Compatibility
- **Screen**: 10.3" Carta E-ink display
- **Resolution**: 1872×1404 (227 PPI)
- **Aspect Ratio**: 4:3
- **Supported Formats**: PDF, EPUB, TXT, etc.
- **Annotation Support**: Yes (useful for dynamic tracking)

### Optimal Viewing Settings
- **PDF Reflow**: Disabled (preserve layout)
- **Zoom Level**: Fit to width or 100%
- **Page Refresh**: Fast mode for quick reference
- **Backlight**: Minimal for extended reading sessions