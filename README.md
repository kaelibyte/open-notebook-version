# open-notebook-version

The public release manifest for [kaelibyte/open-notebook](https://github.com/kaelibyte/open-notebook).

That repository is private, so the app cannot read its `pyproject.toml` or release assets
anonymously. This repository exists only to publish the released version number, so the
app's update check can read it without credentials.

`version.json` is written automatically by a validated workflow in the private
repository when the version in `pyproject.toml` changes. Do not edit it by hand: the
next release replaces it.

`version` must equal the `version` in the private repository's `pyproject.toml`.
