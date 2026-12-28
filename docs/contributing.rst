============
Contributing
============

Dependency management
---------------------

Python dependencies
^^^^^^^^^^^^^^^^^^^

The requirements are listed in ``/pyproject.toml``. We use ``uv`` to manage the
project environment, including the ``uv.lock`` lockfile.

Create and activate the virtual environment with::

    $ uv sync --dev
    $ source .venb/bin/activate

Update the lockfile allowing package upgrades::

    $ uv lock --upgrade

At this point you can also look up new versions beyond our constraints, e.g.::

    $ uv run --with=pip pip list --outdated

The `project lockfile`_ documentation page describes other operations such as
upgrading locked package versions individually.

pre-commit
^^^^^^^^^^

pre-commit is a framework we use for managing and maintaining pre-commit hooks.
The easiest way to discover and apply new updates is to run::

    $ pre-commit autoupdate

Commit the changes and run pre-commit again with::

    $ pre-commit run --all-files

Python version
^^^^^^^^^^^^^^

There is a pinned version of Python in ``/.python-version`` that we use when
packaging our Docker image and other development-oriented tools. The preference
is to use the latest version available. Currently:

.. include:: ../.python-version
   :code:

Building the documentation
--------------------------

From the project root, run::

    $ make -C docs html

The Makefile uses ``uv`` to build the documentation in an isolated environment
with the ``docs`` dependency group. This lets Sphinx use a newer Python without
changing your development environment. Open ``docs/_build/html/index.html`` to
view the result.

Releases
--------

We aim to further enhance and automate our release process.

Please adhere to the following instructions:

1. Update the changelog (use ``scriv collect`` to populate ``CHANGELOG.rst``).
   Submit these changes through a pull request and merge it once all checks have
   passed.
2. Confirm that the checks are also passing in ``main``.
3. Create and push the git tag, e.g.::

    $ git tag v0.7.7
    $ git push origin refs/tags/v0.7.7

   This should have triggered the publishing workflow. Please confirm that the
   new version of the package is available on `PyPI`_ and that the container
   image has been published to the `GitHub Container Registry`_.

GitHub Actions dependencies
---------------------------

Workflow dependencies use version tags in YAML and verified commit
pins in ``.github/workflows/actions.lock``, including transitive actions.
CI checks the lockfile with ``gh-actions-lock`` and lints workflows and
Dependabot configuration with ``arbitre``. These tools do not require bine.

Set ``VERSION`` to the tag pinned in ``.github/workflows/check-actions.yml``::

    gh auth login
    gh extension install github/gh-actions-lock --pin "$VERSION"

After changing an action version, regenerate the lockfile and verify it::

    make lock-actions
    make check-actions
    make lint-actions

The lint target runs pinned ``arbitre`` through ``uvx``. The verification
target checks dependencies against GitHub without changing files. For an offline
coverage-only check, use ``gh actions-lock --verify-local``; it does not verify
upstream provenance. Commit the generated lockfile with workflow changes,
including dependency updates proposed by Dependabot. Review lockfile changes
instead of accepting moved upstream references automatically.

The pedantic lint profile delegates action pinning to the lockfile verifier.
Exceptions for existing repository secrets are documented at their use sites.
PyPI builds run without publishing credentials; a separate job downloads the
distribution artifacts and publishes them through the existing release
environment. It generates PyPI attestations with ``pypi-attestations`` and
uploads through ``uv publish --trusted-publishing always``. The PyPA action
generates a nested action at runtime, which the lockfile tool cannot resolve.


Import FPR dataset from Archivematica
-------------------------------------

a3m loads the FPR dataset from a JSON document
(``a3m/fpr/migrations/initial-data.json``) generated from the upstream
Archivematica project. This section describes how to generate it:

Use a disposable Archivematica database with the latest FPR migrations applied.
Adapt its registry for a3m before exporting it. The JHOVE commands need the
namespace value directly because a3m does not include Archivematica's Python
package. Two rules refer to a disabled format, and the old fiwalk command has
been replaced. JPEG 2000 normalization must let FFmpeg select its decoder.
Recent FFmpeg releases no longer provide the ``libopenjpeg`` decoder::

    manage.py shell

    from django.db.models import F, Value
    from django.db.models.functions import Replace
    from archivematica.dashboard.fpr.models import FPCommand, FPRule

    FPRule.objects.filter(uuid__in=[
        "20cad741-3cf1-4b6a-9e71-d1e8af13ba3f",
        "9e502f30-ba01-4981-8377-dd01ecf2dc5c",
    ]).update(enabled=False)
    FPCommand.objects.filter(
        uuid="928ce834-8830-44cc-a282-4ba1271f7842"
    ).update(enabled=False)
    old = "from archivematica.archivematicaCommon.namespaces import jhoveBNS"
    new = 'jhoveBNS = "{http://schema.openpreservation.org/ois/xml/ns/jhove}"'
    FPCommand.objects.filter(command__contains=old).update(
        command=Replace(F("command"), Value(old), Value(new))
    )
    FPCommand.objects.filter(
        uuid="66ba8388-2cd2-44a7-9d30-5d194d47c75b"
    ).update(
        command=Replace(F("command"), Value(" -vcodec libopenjpeg"), Value(""))
    )

In Archivematica, generate a dump with::

    manage.py dumpdata --format=json fpr > fpr-dumpdata.json

Remove unused models from the document::

    jq --sort-keys --indent 4 '[.[] | select(.model == "fpr.format" or .model == "fpr.formatgroup" or .model == "fpr.formatversion" or .model == "fpr.fpcommand" or .model == "fpr.fprule" or .model == "fpr.fptool")]' fpr-dumpdata.json > output.json

Replace the dataset::

    mv output.json ../../a3m/fpr/migrations/initial-data.json

From the root directory, run the registry sanity checks::

    pytest tests/test_registry.py

Based on the validation issues reported, fix as needed. Make sure that the
``fiwalk`` command is not using a ficonfig file.


.. _PyPI: https://pypi.org/project/a3m/
.. _GitHub Container Registry: https://ghcr.io/artefactual-labs/a3m
.. _project lockfile: https://docs.astral.sh/uv/concepts/projects/#project-lockfile
