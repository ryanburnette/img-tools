# img-tools

Convert, resize, and inspect images with ImageMagick and ExifTool in Docker.
The wrappers build `img-tools:latest` automatically on first use.

## Setup

Start Docker, then add this checkout's `bin/` directory to your shell's PATH.

```sh
export PATH="/path/to/img-tools/bin:$PATH"
```

You can also run commands directly from the checkout, such as
`./bin/heic-to-jpg --help`.

## Commands

Run any command with `--help` for its arguments, options, and defaults.

| Command | What it does |
| --- | --- |
| `convert` | Convert a mix of HEIC, PNG, and JPEG files to `.jpg`. |
| `heic-to-jpg`, `png-to-jpg`, `jpeg-to-jpg` | Convert one input format to `.jpg`. |
| `resize` | Write a resized sibling image. |
| `identify` | Display image information and metadata. |
| `images-auto-orient` | Apply EXIF orientation to JPGs in place. |
| `images-remove-meta` | Clear JPG orientation or strip PNG metadata in place. |

For example, copy photos into the gitignored `work/` directory and run
`convert work/`. The JPG converters keep the source and stop if the
destination exists. Keep a backup before running either in-place command.

The container can read and write the entire current directory and any
additional directories needed to reach the inputs. A file argument exposes
its parent directory.

## Development

Commands in `bin/` use POSIX sh with `set -eu`. Preserve invocation by
absolute path, relative path, and PATH. Keep command-specific usage in
`--help`. Help goes to stdout and usage errors go to stderr.

Use `lib/img-docker` to run container commands. It binds the working
directory and any additional input directories at the same paths inside
the container, skips redundant mounts, and excludes the host root.
Keep argv boundaries intact so paths with spaces work. The JPG helper
publishes a completed sibling with a hard link so concurrent conversions
can't replace an existing destination.

The Dockerfile installs the HEIC and JPEG delegates alongside ImageMagick.
Keep the downloaded ExifTool launcher version aligned with Alpine's Perl
module, and keep the image free of an entrypoint so wrappers can pass
commands directly.

Run ShellCheck and shfmt on changed shell code. After Dockerfile changes,
rebuild with `docker build -t img-tools .` and smoke-test with
`./bin/identify IMAGE`.
