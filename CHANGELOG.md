# SoulsFormatsNEXT Local Changelog

Local compatibility edits carried for the EldenVins MSB actor-field sidecar.

## 2026-05-20

1. Changed `PARAM.ApplyParamdef` so `AppliedParamdef` is assigned only after
   every row successfully parses. This prevents a failed paramdef application
   from leaving a PARAM in a half-applied state that later code treats as
   writable.

## 2026-05-21

1. Removed the stale conditional `System.Text.Encoding.CodePages` 4.7.0
   package reference so `SoulsFormats` compiles and publishes with the active
   8.0.0 assembly it requests at runtime.

## 2026-05-24

1. Updated `BouncyCastle.Cryptography` from `2.4.0` to `2.6.2` for the local
   EldenVins build.

## 2026-05-24 Sidecar Carry-Forward

1. Kept Elden Ring `MSBE.Part.Asset` writes permissive when shipped maps carry
   dangling T54-style asset references.
2. Applied the `AppliedParamdef` safety behavior to both normal and
   regulation-versioned paramdef application paths in the current upstream
   parser.
