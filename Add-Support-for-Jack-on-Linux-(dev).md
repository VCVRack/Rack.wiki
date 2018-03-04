As of now (v0.5, See https://github.com/VCVRack/Rack/issues/82 for any changes) the release version of Rack does not include support for Jack audio on Linux.

Jack audio support can be enabled when compiling Rack from source.

On Ubuntu for example, make sure you have `libjack-jackd2-dev` installed.

Before compiling dependencies, run

- For Rack version **0.6** (and above)

```bash
make dep RTAUDIO_ALL_APIS=1
```

- For Rack version **0.5**

```bash
make dep RTAUDIO_FLAGS="-DAUDIO_LINUX_ALSA=ON -DAUDIO_UNIX_JACK=ON"
```

and continue with the Rack build instructions.
