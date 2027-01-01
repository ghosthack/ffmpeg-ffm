# Using ffmpeg-ffm

Things to get right when calling FFmpeg from Java. Start with the [README](../README.md).

## Decoder send/receive loop

Demuxers may return zero-sized packets (Ogg/Theora does this for duplicate
frames). Do not pass those packets to `avcodec_send_packet`: libavcodec treats
an empty packet like a decoder drain, so a later data packet can fail with
`EINVAL`. `DecoderSupport.hasPayload(packet)` distinguishes packets that are
safe to send.

The send/receive API also requires callers to retain and resend the same packet
when `avcodec_send_packet` returns `EAGAIN`; reading a replacement packet loses
input. Use `DecoderSupport.averrorEagain()` for the platform-specific native
error value. `ThreadedTheoraSmokeTest` is the complete buffered example,
including empty-packet filtering, packet retention, and final draining.

## Packet remuxing

The native bundle includes the MP4/MOV family (`mov`, `mp4`, `ipod`, `3gp`,
`3g2`), Matroska/WebM, AVI, Ogg, single-image (`image2`/`image2pipe`), APNG,
GIF, WebP, MP3, FLAC, and WAV muxers. The single-image muxers cover JPEG, PNG,
WebP, and JPEG XL packet output. Encoders remain disabled: callers create an
output context and streams, copy codec parameters, rescale packet timestamps,
and pass the original encoded packets to `av_interleaved_write_frame`.
`RemuxSmokeTest` verifies that the curated muxers are present and that
same-container remuxing preserves encoded packet payloads.

Muxer availability alone does not prove that remuxing removes metadata carried
inside an encoded packet or a format-required header. Applications must verify
that property per format rather than treating this bundle as a metadata policy.

The binding deliberately exposes raw libavformat policy rather than deciding
which container or stream metadata an application should retain. Callers own
that allowlist and should preserve presentation-critical stream parameters and
side data when constructing the output.

## YUV→RGB colourspace

A bare `sws_getContext` decodes YUV with the BT.601 matrix and, for non-`yuvj`
formats, limited range. BT.709 (HD) content then comes out colour-shifted
(e.g. 220,40,40 red renders as 204,21,42). Tell the context the source matrix
and range from the frame (since 0.3.8):

1. `sws_getColorspaceDetails(...)` to read the current tables and settings;
2. `sws_setColorspaceDetails(ctx, sws_getCoefficients(AVFrame.colorspace(f)),
   AVFrame.color_range(f) == AVCOL_RANGE_JPEG() ? 1 : 0, <table, dstRange,
   brightness, contrast, saturation as read>)`.

`sws_getCoefficients` takes `AVColorSpace` values directly. `AVCOL_SPC_UNSPECIFIED`
falls back to BT.601, so pick your own default (commonly BT.709 for HD) when the
frame is untagged. `SwscaleColorspaceTest` is the worked example.

## Generated indexed accessors

jextract 22 generates indexed array-field accessors (e.g.
`AVFrame.linesize(frame, 0)`) whose VarHandle is built from the field's own
layout, so they read relative to the **struct start**, not the field offset —
wrong for every array field not at offset 0. Use the field-slice form instead:

```java
int linesize0 = AVFrame.linesize(frame).getAtIndex(ValueLayout.JAVA_INT, 0);
```
