# Project Notes

*A summary written with AI assistance. It is not a chat transcript.*

## What was built

A single-page tool that decodes CINs and checks the format of LLPINs in batches. It is plain HTML, CSS and JavaScript with no dependencies or build step, and processes data in the browser.

## CIN structure

Example: `U72900KA2015PTC123456`

| Characters | Example | Meaning |
|---|---|---|
| 1 | `U` | Listing status (`L` listed, `U` unlisted) |
| 2-6 | `72900` | Industry code |
| 7-8 | `KA` | State code |
| 9-12 | `2015` | Year of incorporation |
| 13-15 | `PTC` | Company type |
| 16-21 | `123456` | Registration number |

## Design decisions

- **Invalid versus Check:** input that does not match the pattern is *Invalid*. A matching CIN with an unknown state or type code, or an implausible year, is marked *Check*.
- **Safe output:** input is written to the page as text, not HTML.
- **Safe export:** CSV values that a spreadsheet could run as a formula are prefixed with an apostrophe.

## Testing

Checked in a headless browser with sample, lowercase, malformed and unsafe inputs, including CSV download and the Clear button. Layout was checked at desktop and phone widths. There is no automated test suite in the repository.

## Limitations

- Format checks only; registration is not verified against MCA records.
- Industry codes are shown but not translated into descriptions.
- Spreadsheet programs may drop leading zeros when opening the CSV. Import those columns as text.
- Identifiers separated only by spaces are not split.
