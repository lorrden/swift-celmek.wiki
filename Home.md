# Implementation of Various Astronomical Algorithms

This was initially started as a port of the C-celmek library, however it has grown in scope to attempt to implement most algorithms from Meeus as well.

In addition the library should be "swiftified".

Some Meeus algorithms were already implemented in the C-version.

These algoritms are implemented

- VSOP87
- ELP2000 82b
- Goffin2000

From Meeus (second edition) we have:

- Ch 1: Hints and Tips
  - [ ] Example 1.a: Right ascensions / hour angle conversion
  - [ ] Negative angles
- Ch 2: About Accuracy
  - [ ] Mean geometric longitude of the Sun
  - [ ] Mean longitude of the Moon (see Ch 47)
- Ch 3: Interpolation
  - [ ] Equation 3.3: Interpolation formula
  - [ ] Example 3.a: Interpolation
  - [ ] Example 3.b: Interpolation
  - [ ] Example 3.c: Interpolation
  - [ ] Example 3.d: Interpolation
  - [ ] Equation 3.8: Five tabular values
  - [ ] Example 3.e: Interpolation
  - [ ] Equation 3.12: Interpolation to halves
  - [ ] Example 3.f: Interpolation
  - [ ] Equation 3.13: Lagrange's interpolation formula
  - [ ] Example 3.g: Interpolation
- Ch 4: Curve Fitting
  - [ ] Equation 4.1: Linear equation
  - [ ] Equation 4.2: Least squares
  - [ ] Example 4.a
  - [ ] Equation 4.3: Correlation coefficient
  - [ ] Example 4.b
  - [ ] Equation 4.5: Quadratic curve fitting
  - [ ] Equation 4.6: Quadratic curve fitting
  - [ ] Equation 4.7: General curve fitting
  - [ ] Example 4.c
  - [ ] Example 4.d
- Ch 5: Iteration
  - [ ] Example 5.a
  - [ ] Example 5.b
  - [ ] Example 5.c
  - [ ] Example 5.d
- Ch 6: Sorting Numbers
- Ch 7: Julian Day
  - [ ] General remarks examples for tests
  - [ ] Calculation of the JD: Gregorian 
  - [ ] Calculation of the JD: Julian
  - [ ] Example 7.a
  - [ ] Example 7.b
  - [ ] Example dates on p62
  - [ ] Julian day at Jan 0.0
  - [ ] Leap years: Gregorian
  - [ ] Leap years: Julian
  - [ ] MJD
  - [ ] Calendar date from the JD
  - [ ] Example 7.c
  - [ ] Example 7.d
  - [ ] Day of the week
  - [ ] Example 7.e
  - [ ] Day of the year
  - [ ] Example 7.f
  - [ ] Example 7.g
  - [ ] Month and day from day of year
- Ch 8: Date of Easter
  - [ ] Gregorian Easter
  - [ ] Julian Easter
- Ch 9: Jewish and Moslem Calendars
  - [ ] Example 9.a
  - [ ] Example 9.b
  - [ ] Example 9.c
- Ch 10: Dynamical Time and Universal Time
- Ch 11: The Earth's Globe
- Ch 12: Sidereal Time at Greenwich
- Ch 13: Transformation  of Coordinates
- Ch 14: The Parallactic Angle, and three other Topics
- Ch 15: Rising, Transit, and Setting
- Ch 16: Atmospheric Refraction
- Ch 17: Angular Separation
- Ch 18: Planetary Conjunctions
- Ch 19: Bodies in Straight Line
- Ch 20: Smallest Circle containing three Celestial Bodies
- Ch 21: Precession
- Ch 22: Nutation and the Obliquity of the Ecliptic
- Ch 23: Apparent Place of a Star
- Ch 24: Reduction of Ecliptical Elements from one Equinox to anther one
- Ch 25: Solar Coordinates
- Ch 26: Rectangular Coordinates of the Sun
- Ch 27: Equinoxes and Solstices
- Ch 28: Equation of Time
- Ch 29: Ephemeris for Physical Observations of the Sun
- Ch 30: Equation of Kepler
- Ch 31: Elements of the Planetary Orbits
- Ch 32: Positions of the Planets
- Ch 33: Elliptic Motion
- Ch 34: Parabolic Motion
- Ch 35: Near-parbolic Motion
- Ch 36: The Calculation of some Planetary Phenomena
- Ch 37: Pluto
- Ch 38: Planets in Perihelion and in Aphelion
- Ch 39: Passages through the nodes
- Ch 40: Correction for Parallax
- Ch 41: Illuminated Fraction of the Disk and Magnitude of a Planet
- Ch 42: Ephemeris for Physical Observations of Mars
- Ch 43: Ephemeris for Physical Observations of Jupiter
- Ch 44: Positions of the Satellites of Jupiter
- Ch 45: The Ring of Saturn
- Ch 46: Positions of the Satellites of Saturn
- Ch 47: Position of the Moon
- Ch 48: Illuminated Fraction of the Moon's Disk
- Ch 49: Phases of the Moon
- Ch 50: Perigee and Apogee of the Moon
- Ch 51: Passages of the Moon through the Nodes
- Ch 52: Maximum Declinations of the Moon
- Ch 53: Ephemeris for Physical Observations of the Moon
- Ch 54: Eclipses
- Ch 55: Semidiameters of the Sun, Moon and Planets
- Ch 56: Stellar Magnitudes
- Ch 57: Binary Stars
- Ch 58: Calculation of a Planar Sundial