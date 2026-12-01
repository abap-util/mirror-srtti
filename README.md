# S-RTTI mirror

[S-RTTI](https://github.com/sandraros/S-RTTI), renamed to the `zabaputil_`
namespace of [abap-util](https://github.com/abap-util/abap-util), with the
local patches of `.github/scripts/patch.mjs` applied after every run.

The `build` workflow regenerates `src/` from upstream every week. Consumers
take `src/` from here:

* abap-util vendors it into `src/00/02` as it is
* abap2UI5 vendors it into `src/00/02` and renames the objects to its own
  namespace (`zabaputil_cl_srt_typedescr` becomes `z2ui5_cl_ui5_srt_type`) -
  see its `.github/workflows/vendor-mirror.yaml`

## License

S-RTTI is the work of sandraros, published under the MIT License -
[LICENSE](LICENSE) carries upstream's copyright notice next to that of this
mirror, whose renaming and patches are under the same licence. A project that
takes `src/` from here carries that notice along.
