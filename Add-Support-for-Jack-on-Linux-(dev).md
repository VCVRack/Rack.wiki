As of now (v0.5, See https://github.com/VCVRack/Rack/issues/82 for any changes) Rack does not include support for Jack audio on Linux. However, it can be achieved by manually compiling RtAudio with jack support:

On Ubuntu for example, make sure you have `libjack-jackd2-dev` installed.

```bash
make dep RTAUDIO_ALL_APIS=1
```
