# FileSure CIN & LLPIN Decoder

Batch CIN and LLPIN decoder for Indian business identifiers.

**Live demo:** https://andysr26.github.io/filesure-cin-llpin-decoder/

## Overview

- **CIN** (Corporate Identification Number): 21-character company identifier, decoded into its parts
- **LLPIN** (Limited Liability Partnership Identification Number): format check only, as it carries no further details

## Usage

1. Open `index.html` in a browser.
2. Paste identifiers, one per line (commas, semicolons and tabs also work).
3. Click **Decode**. Click **Download CSV** to save the results.

## Example

| Input | Result |
|---|---|
| `U72900KA2015PTC123456` | Unlisted, industry code 72900, Karnataka, 2015, private limited company, registration no. 123456 |
| `AAB-1234` | LLPIN, valid format |
| `ABC123` | Invalid: not a CIN or LLPIN |

The examples are made up to show the format.

## Limitations

The decoder checks format only. It does not confirm that a company or LLP is registered; verify that on the MCA portal.

## Files

- `index.html` - Decoder interface and logic
- `NOTES.md` - Project notes: design, testing and limitations
- `.nojekyll` - Disables Jekyll processing on GitHub Pages
- `ai-chats/` - Directory for AI chat exports
