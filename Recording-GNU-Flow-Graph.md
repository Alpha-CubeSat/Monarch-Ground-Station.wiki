[SpriteRecorder_RTL.grc](https://github.com/Alpha-CubeSat/Monarch-Ground-Station/blob/main/SpriteRecorder_RTL.grc)

## RTL-SDR-Source

Interface of RTL-SDR, note that the sample rate should be identical to the hardware specification.

## Rational Resampler

Resampling the signal from SDR-Source, changing the decimation and interpolation will change the output signal sampling frequency.

## File Sink

Output block, output file path can be configured in this block.