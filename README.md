# ricemath for Ada

One Alire crate, `ricemath`, with 58 engineering and mathematics libraries for Ada 2022.
Every unit is named `Ricemath_<Library>`, so use only what you need.

**Status: preview (0.1.0).** Tested with GNAT 16.1 on Linux x86-64: the whole crate compiles
and a user program builds and runs against it. The libraries' own test programs behave the
same in the combined crate as they do alone, but many of them do not yet run cleanly in
either place. Do not rely on a result without your own check. The crate is written with AI
help; Kevin J. Rice is responsible for it.

## Use it (without the Alire index)

In your own crate:

    alr with ricemath --use=https://github.com/ricemath/ricemath-ada --commit=<commit hash>

Then in your code, for example `with Ricemath_Padic;`.

The crate is not in the Alire community index yet. The name and version stay the same when
it is, so only the `--use` and `--commit` parts go away.

## For maintainers

The files under `libs/` are copied from the `ricemath/ricemath-<library>` repositories by
`tools/ada_bundle.py`. Change them there, not here.

## Licence

MIT OR Apache-2.0.
