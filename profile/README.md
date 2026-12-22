<p align="center">
  <img src="https://raw.githubusercontent.com/naalu-lang/.github/main/profile/naalu-hero.svg" alt="Naalu. Public preview coming soon. Two wave crests are 50 cm apart." width="100%">
</p>

**Naalu is a programming language for science and engineering.** Write equations with physical units, check them against known results, and compile them to native code.

The compiler and packages are private while we prepare the public preview. [Follow Naalu](https://github.com/naalu-lang) for updates.

## Measuring a sound wave

A sound wave travels at 340 m/s with a frequency of 680 Hz. How far apart are its crests?

```text
speed = 340m/s
frequency = 680Hz

wavelength = speed / frequency
show wavelength in cm
test wavelength == 50cm
```

The crests are **50 cm** apart, as shown above. The last line checks that answer each time you run the worksheet.

Change `speed / frequency` to `speed + frequency` and the compiler catches the mistake before the calculation runs.

```text
error: cannot add Hz to m/s
```

## What would you calculate?

[Suggest a scientific example](https://github.com/naalu-lang/.github/issues/new?title=Example%20request%3A%20) for the preview. Tell us the formula, the units you work with and the result you expect.
