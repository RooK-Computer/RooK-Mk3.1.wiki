Unfortunately, a design flaw heavily impacts RooK MK3.1's network performance. But as one can install an external antenna, there is an option.
You can find an STL for the back panel with a 6.5 mm hole, which perfectly fits [this](https://www.berrybase.de/antennenkit-fuer-raspberry-pi-compute-module-4-5) antenna.

## Enabling the external antenna

Once installed, a simple Option has to be added to config.txt:

```
dtparam=ant2
```
