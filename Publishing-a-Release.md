# Publishing a Release

1. Set [`__version__` in
   metadata.py](https://github.com/jab/bidict/blob/caf703e959ed4471bc391a7794411864c1d6ab9d/bidict/metadata.py#L10)
   to `X.Y.Z.rc1` (from e.g. `X.Y.Z.dev0`),
   commit, and push to a topic branch.

1. Create and push a corresponding tag,
   as explained in
   [release-to-test-pypi.yml](https://github.com/jab/bidict/blob/caf703e959ed4471bc391a7794411864c1d6ab9d/.github/workflows/release-to-test-pypi.yml#L5-L14).
   *Note the lack of a "v" prefix for this "rc" tag.*

   A corresponding workflow run should appear
   [here](https://github.com/jab/bidict/actions?query=workflow%3A%22Release+to+Test+PyPI%22).
   Confirm it succeeds,
   then confirm that the new release candidate
   [appears on Test PyPI](https://test.pypi.org/project/bidict/#history).

   Next confirm that
   `pip install --pre -i https://test.pypi.org/simple bidict`
   installs the new release candidate,
   e.g. via `python -c 'import bidict; print(bidict.__version__)'`,
   and that the new version otherwise behaves as expected.

   Finally, remove the rc tag and topic branch,
   along with associated automatically-published artifacts
   like `https://bidict.readthedocs.io/en/X.Y.Z.rc1/`
   (log into readthedocs and go to
   https://readthedocs.org/projects/bidict/ to edit versions).

1. Set [`__version__` in
   metadata.py](https://github.com/jab/bidict/blob/caf703e959ed4471bc391a7794411864c1d6ab9d/bidict/metadata.py#L10)
   to `X.Y.Z`,
   update the corresponding entry in
   [CHANGELOG.rst](https://github.com/jab/bidict/blob/main/CHANGELOG.rst)
   to show today's date,
   amend-commit, and push to `main`.

1. Create and push a corresponding `vX.Y.Z` tag.
   *Note the initial "v"*
   (as distinct from the "rc" tags).

   A corresponding workflow run should appear
   [here](https://github.com/jab/bidict/actions?query=workflow%3A%22Release+to+PyPI%22).
   Confirm it succeeds,
   then confirm that the new release candidate
   [appears on PyPI](https://pypi.org/project/bidict/#history).

   Next confirm that
   `pip install -U bidict`
   installs the new release,
   e.g. via `python -c 'import bidict; print(bidict.__version__)'`,
   and that the new version otherwise behaves as expected.

   Also confirm that `https://bidict.readthedocs.io/en/X.Y.Z/`
   shows the documentation for the new release
   (log into readthedocs and go to
   https://readthedocs.org/projects/bidict/ to edit versions if necessary).

1. Create a corresponding release on GitHub
   from the `https://github.com/jab/bidict/releases/tag/vX.Y.Z` tag.
   Check the [previous releases](https://github.com/jab/bidict/releases/)
   to follow the same format.

1. Set [`__version__` in
   metadata.py](https://github.com/jab/bidict/blob/caf703e959ed4471bc391a7794411864c1d6ab9d/bidict/metadata.py#L10)
   to e.g. `X.Y.<Z+1>.dev0`,
   commit, and push to `main`.

1. Log into TideLift and update the
   [Security maintenance plan](https://tidelift.com/lifter/package/pypi/bidict/tasks/31769)
   to account for the new release.
   *Note: TideLift may not pick up the new version right away.*