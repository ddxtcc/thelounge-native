# Vendored GPUI video player

Source: `gpui-video-player` 0.1.2 from crates.io
(<https://github.com/cijiugechu/gpui-video-player>, MIT).

It is vendored because upstream 0.1.2 requires `gpui = "0.2"`, while this app
tracks GPUI 0.3. The next upstream release is expected to target GPUI 0.3;
drop this directory and the `[patch.crates-io]` entry once it does.

Changes against the published 0.1.2 crate:

- `Cargo.toml`: `gpui` requirement raised to `0.3`; examples and dev-dependencies
  removed so the fork builds as a library only.
- `src/element.rs`: removed the manual `impl IntoElement for VideoElement`.
  GPUI 0.3 provides a blanket impl for every `Element`.
- `src/element.rs`: `Window::paint_image` gained an `image_bounds` argument;
  pass the element bounds and the fitted destination bounds.
- `src/element.rs`: macOS `Window::paint_surface` now takes an objc2
  `CFRetained<CVPixelBuffer>`. Retain the CoreVideo buffer for the frame and
  pass the objc2 type; `objc2-core-foundation` and `objc2-core-video` are added
  as macOS-only dependencies.
