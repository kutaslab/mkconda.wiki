## To build and test

In the local mkconda repo on a working (not master) branch ...

. wipe previous builds like so: `git rm ./conda/conda-bld/linux-64/mkconda*.tar.bz2`

. run `make mkconda` and monitor for trouble.

. confirm the versioned package tarball mkconda-blablah.tar.bz2 landed in `./conda/conda-bld/linux-64/`

. git commit and make sure the new tarball was added to the git repo

. git push origin 

. monitor the TravisCI build for trouble

## To release 

Release versions must be N.N.N for the Major.Minor.Patch semantic versioning.

1. In the local repo on a working branch, update the Major.Minor.Patch version string in `conda/meta.yaml`, ensure it is not already in use in `kutaslab/mkconda`

2. Build as above with the commit message `Release N.N.N` for the new version string

3. On github, pull into master, confirm TravisCI passes

4. On github make a new release with (exactly) tag vN.N.N and (exactly) label N.N.N and description text.

## Why

For TravisCI, the mkconda metapackage tar.bz2 is prebuilt in `/tmp/mkconda` on the local machine b.c. the dependency resolution during `conda build` and `conda create` is slow and TravisCI may time out.

The steps roughly mimic TravisCI

1. set up and activate minimal env for conda building (`/tmp/mkconda/build_env`)
2. `conda build conda`

The pre-build steps are  `scripts/create.sh`