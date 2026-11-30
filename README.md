# S-RTTI mirror

[S-RTTI](https://github.com/sandraros/S-RTTI), renamed to the `zabaputil_`
namespace of [abap-util](https://github.com/abap-util/abap-util), with the
local patches of `.github/scripts/patch.mjs` applied after every run.

Every object carries the `util_` segment of abap-util: `zcl_srtti_typedescr`
becomes `zabaputil_cl_util_srt_type`, `zcx_srtti` `zabaputil_cx_util_srt` - the
`descr` ending is dropped so that every name stays at 29 characters or less
(abap-util's rename check adds one); `abaplint_rename.json` names each one.
Until 2026-11 they were `zabaputil_cl_srt_typedescr`, ...

The `build` workflow regenerates `src/` from upstream every week. Consumers
take `src/` from here:

* abap-util vendors it into `src/00/02` as it is
* abap2UI5 vendors it into `src/00/02` and renames the objects to its own
  namespace (`zabaputil_cl_util_srt_type` becomes `z2ui5_cl_ui5_srt_type`) -
  see its `.github/workflows/vendor-mirror.yaml`
