# Star table

`stars.csv` is adapted from the [HYG Database](https://codeberg.org/astronexus/hyg) v4.4 by David Nash (astronexus).

**License:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) ([full text](LICENSE.txt)), the same as the original.

## Changes from the original

- Kept stars that reach magnitude 7.0 or brighter as seen from somewhere on the app's route, plus stars that are magnitude 7.0 or brighter from the Sun, or within 20 parsecs of it.
- Removed the Sun.
- Kept only the columns below.

The app bundles the same 86,624 stars in a compact binary form.

## Columns

Lines starting with `#` are comments.

| Column | Meaning |
|---|---|
| `hip` | Hipparcos number (blank if none) |
| `proper` | Proper name (blank if none) |
| `con` | IAU constellation abbreviation |
| `mag` | Apparent V magnitude as seen from the Sun |
| `ci` | B−V color index (blank if unknown) |
| `x`, `y`, `z` | Position in parsecs, Sun at the origin, ICRS (J2000) equatorial axes. Stars with unknown parallax are placed at 100,000 pc |
| `map` | 1 for stars that are magnitude 7.0 or brighter from the Sun, or within 20 pc |
