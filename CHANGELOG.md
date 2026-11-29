# Changelog

## 0.1.2 — 2026-11-29

### Changed

- Internal: the call of `finish` in the encoder passes its `var` argument with the `var` marker, so a program that depends on the package builds with no E2050 warning. No signature and no answer changed.

## 0.1.1 — 2026-10-25

A call that passes a variable to a `var` parameter now writes the `var` marker, which the 0.21.1 compiler asks for (E2050).  The package needs Novo 0.21.1 or later.  A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.1.0 — 2026-09-28

The first implementation of the interface published as 0.0.1: the
whole format, decoded and encoded.

The differential fixture writes colour space 1 in every four-channel
case, as the header the test encodes with does.  The streaming suite
expects 32 bytes as the largest 2 by 1 RGBA file, the size qoi.h gives,
and the offsets the reference encoder reaches.

### Added

- `qoidec` decodes in chunks of any size, checks the header field by
  field, refuses an image of 400,000,000 pixels or more as `qoi.h`
  does, and checks the end marker as soon as it arrives.
- `qoienc` writes the bytes the reference encoder writes, which the
  official test images and a differential against `tools/qoiref.py`
  confirm.
- `tools/qoiref.py`, a Python codec and PNG reader, and the corpus,
  differential and stream suites.

### Changed

These break code written against 0.0.x.

- `qoi.write_header`, `qoiop.write_op`, `qoienc.start`, `push`,
  `push_samples` and `finish` take their output buffer as a `var`
  parameter and write into it in place.  A caller passes a `var` name
  or a new buffer; `QoiWrite.buf` is a `var` field, so a `var` write
  result can be passed back in.
- `qoienc.push_samples` fails the encoder with `QoiBadChannels` for a
  channel count other than 3 or 4, where the interface said nothing.
- A run is written with the image's last pixel, so `qoienc.finish`
  writes only the end marker.
- A pixel pushed into a three-channel image is taken as opaque.
- The dependency is color-nv `^0.1.1`, and the toolchain floor is
  0.14.0.

### Removed

- `tests/embedded_probe.nv` and the README's section on running on a
  microcontroller.  The pixel type is color-nv's `Srgba8`, a plain
  struct, which an embedded build refuses to construct, so the claim
  could not be made good.

## 0.0.2 — 2026-09-15

- README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1

- The interface, covering the whole format: the fourteen-byte header,
  all six opcodes, the sixty-four-entry running array, a feed-and-drain
  decoder and a whole-buffer one, and an encoder that writes into a
  caller-supplied buffer or allocates its own.
- Every body is `todo()`. Nothing is implemented.
