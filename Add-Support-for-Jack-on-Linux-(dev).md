As of now (v0.5, See https://github.com/VCVRack/Rack/issues/82 for any changes) Rack does not include support for Jack audio on Linux. However, it can be achieved by manually compiling RtAudio with jack support:

On Ubuntu for example, make sure you have `libjack-jackd2-dev` installed.

In your rack folder execute the following commands _after_ following the Rack build instructions:

```bash
cd dep/rtaudio
./autogen.sh
./configure --with-jack --with-alsa
make
cp -a .libs/librtaudio.so* ../lib/
cd ../../
make
```

After Rack finished compilation you should be able to select "JACK" as an Audio driver at the audio interface.

