# A raw JSON value is left out only when it is nil

Status: Decided.

## The problem

A protocol field of the type `any` is a `jsonv2.Value` in Go. A `jsonv2.Value`
holds raw JSON text. Each optional field had the tag `omitempty,omitzero`. With
the rules of `encoding/json/v2`, `omitempty` leaves out a field that encodes as
`""`, `null`, `{}` or `[]`. For a raw value, these four values are real values.

The browser reads an absent field as `undefined`. `chromedp.SetValue(sel, "")`
sends a `runtime.CallArgument` with the value `""`. The encoder left out the
field, the function got `undefined`, and `SetValue` returned an error. A
`nil`, an empty map or an empty slice had the same problem.

## The rule

The tag of an optional field whose Go type is `jsonv2.Value` has `omitzero`
and no `omitempty`. A `nil` value is the zero value, so it is still left out.
The values `""`, `null`, `{}` and `[]` stay in the message. A required field
keeps a tag without either option. A slice of raw values, such as
`[]jsonv2.Value`, keeps `omitempty,omitzero`.

`StructDef` in `gen/gotpl/util.go` writes the tag. The test
`TestCallArgumentKeepsEmptyValues` in `gencmd/testdata/generated_test.go.txt`
encodes a `runtime.CallArgument` with each of the four values. The test of the
package `cdp/jsonv2` encodes a field with the same tag.

## What changes

The rule changes the tag of 26 fields. The browser receives three of them:

1. `runtime.CallArgument.Value`. This is the fix.
2. `runtime.SerializationOptions.AdditionalParameters`. An empty object now goes
   to the browser as `{}`, and the browser reads it as no parameters.
3. `cdproto.Message.Params`. A command whose parameters encode as `{}` now
   sends `"params":{}`. `chromedp` sends no parameters when the command has
   none. The browser reads `{}` and an absent field in the same way.

The other fields are in results, events and types that the browser sends, such
as `runtime.RemoteObject.Value`. The tag does not change how a field decodes.
If a program encodes such a value again, `""`, `null`, `{}` and `[]` now stay
in its output, as the browser sent them.
