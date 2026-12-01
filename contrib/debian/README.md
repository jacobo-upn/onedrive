# Local Debian package helper

`build-deb.sh` builds a local binary `.deb` from the current OneDrive client source tree. It is a convenience for local testing, not an official Debian package or a Debian source-package workflow.

From the repository root, configure the client and run the helper:

```sh
./configure DC=ldc2
sh contrib/debian/build-deb.sh
```

The helper builds from a temporary source snapshot and writes the resulting `onedrive_<version>_<architecture>.deb` to the repository root. It requires `dpkg-deb`, `dpkg-shlibdeps`, `dpkg-architecture`, `make` and `tar`, in addition to the dependencies needed to build the client. Set `DC` when invoking the script to select a different D compiler.

The package contains the OneDrive client and its runtime library dependencies. It does not install or manage the package automatically. Review the package and stop any running monitor before installing it. This helper does not replace distribution packaging or maintainer review.
