# Progress

This file records where the work stands, so that a session that ends or
crashes can resume. Update it when a piece of work starts or ends. Work that is
known and not done goes in [`BACKLOG.md`](BACKLOG.md), and a decision goes in
[`decisions/`](decisions/README.md).

## Where the work stands

On 2026-10-03 the new generator was pushed to `main`. It has these parts:

- Standard `text/template` templates, and `encoding/json/v2` in the generated
  code. On 2026-10-06 the subpackage `cdp/jsonv2` took over the JSON names, so
  that `cdproto` builds with Go 1.25. `pdlgen` itself uses the current Go.
- Two rewrites: name stuttering and the extraction of inline enums.
- The command is `pdlgen`, built on `ox`, and the module is
  `github.com/chromedp/pdlgen`.
- The `Test` and `Update` workflows, and `.github/scripts/update.sh`, which tags
  `cdproto` as `v0.<Chromium major>.<patch>`.
- Documents, decisions and agent skills.

On 2026-10-04 the typed API was merged to `main`. The generator writes the typed
API of `docs/API.md`. A command is a value of the type `cdp.Command`, an event is
a value of the type `cdp.Event`, and `cdp.Call` and `cdp.Events` run them. A test
builds a generated package and runs the API against it. The same day the
maintainer approved the generics and iterators API, the pipe transport, the
visible window option and the port of the examples.

On 2026-10-04 three fixes followed, each in its own commit on `main`. An optional number that zero can mean something for is now a pointer,
from a table of 71 fields. See
`decisions/2026-10-04-an-optional-number-can-be-a-pointer.md`. This fixes issue
30 of `cdproto`. `network.CookiePartitionKey` decodes the plain string of older
Chrome versions and the object. `cdp.ErrInvalidContext` is gone, and the package
comment of `cdproto.go` says what the package is. These changes
break the build of a caller that uses a listed field. `cdproto` v0.157.4
released them, and `chromedp` v0.18.0 adapted to it.

`cdproto` v0.157.3 is the first release with the typed API, and `chromedp`
v0.17.0 uses it. `cdproto` v0.157.0, v0.157.1 and v0.157.2 have the old API.

On 2026-10-06 the generated code started to build with Go 1.25, and a new
Chromium or V8 version alone no longer makes a release. `cdproto` v0.157.8
was the first release with `cdp/jsonv2`. See
`decisions/2026-10-06-the-subpackage-cdp-jsonv2-hides-the-json-package.md` and
`decisions/2026-10-06-a-new-chromium-version-alone-makes-no-release.md`.

On 2026-12-09 an optional field of the type `any` stopped having `omitempty` in
its tag. Before, a `runtime.CallArgument` with the value `""`, `null`, `{}` or
`[]` reached the function as `undefined`, and `chromedp.SetValue(sel, "")`
failed. The change touches the tags of 26 fields. See
`decisions/2026-12-09-a-raw-json-value-is-left-out-only-when-nil.md`. `cdproto`
needs a new release, and then `chromedp` moves to it.

## Waiting

- The open questions at the end of [`PLAN.md`](PLAN.md) wait for the maintainer.
