# Variable Naming #

```
variableName := <noun><quantity>_<units>
units := <unitsNumerator>$<unitsDenominator>
unitsNumerator := <unit>[_<unit>[_<unit>[...]]]
unitsDenominator := <unit>[_<unit>[_<unit>[...]]]
```

To represent a `units` with `unit` multiplicity, e.g. acceleration, one would use standard numerals as exponents, e.g. `m$s2`.

Both base and derived units may be used. In general, the most well-known or shortest representation should be used. We're apparently using Imperial units, sooooo... not sure if there are any complicated derived units, but we shouldn't need them anyway.

Examples:

`imageWidth_px`
`robotSpeed_ft$s`
`leftFrontWheelAcceleration_ft2$s`