# signalk-marlec-plugin

SignalK plugin for Marlec Charge Controllers.

Currently supported:
- Rutland 1200 Marine Windcharger

A serial cable from the charger is required, e.g. the [Marlec Controller Interface Lead](https://www.marlec.co.uk/product/marlec-controller-interface-lead).

Values are published under the "electrical.chargers.*" path.

The plugin can use the Wind Generator Current to provide a very rough estimate of the Apparent Wind Speed. If this and Debug are enabled, then in addition to "environment.wind.speedApparent" these paths are also set:
- "environment.wind.speedApparentMarlec" - set to the same as "environment.wind.speedApparent".
- "environment.wind.speedApparentMarlecLog" - result of the Logarithmic calculation used at or below 7 m/s.
- "environment.wind.speedApparentMarlecLinear" - result of the Linear calculation used above 7 m/s.