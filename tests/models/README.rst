Regenerating the example models
==============================

``tests/files/example-models.yaml`` reconstructs the schema represented by the
original test models. It preserves their JSON property names, nullable fields,
enum values, and discriminator mapping. The generated Python names and
keyword-only constructors follow the current template.

``pom.xml`` pins the published ``pyansys-swagger-codegen`` template version
and Swagger Codegen Maven plugin version. The template is downloaded from the
``ansys/openapi-client-template`` GitHub Packages Maven registry.

Download and generate
---------------------

Run the following PowerShell commands from the repository root. Java and Maven
must be installed. Set ``SERVER_USERNAME`` to your GitHub username and
``SERVER_PASSWORD`` to a token with ``read:packages`` and access to the private
template repository. Authorize the token for the organization if required.
The Maven settings file reads these credentials from the environment; never
put the token in a command argument or commit it.

.. code-block:: powershell

    $env:SERVER_USERNAME = Read-Host "GitHub username"
    $env:SERVER_PASSWORD = Read-Host "GitHub Packages token" -MaskInput
    mvn --batch-mode --update-snapshots -s .m2\settings.xml generate-sources
    Remove-Item Env:SERVER_PASSWORD
    Copy-Item target\generated-test-bindings\src\tests\models\*.py tests\models

To select a different published template, add
``-Dswagger-template-version=X.Y.Z-SNAPSHOT`` to the Maven command.

Manual workflow
---------------

Run ``Regenerate test bindings`` from GitHub Actions after this change is
merged. The optional ``template_version`` input selects a published version;
leaving it blank uses ``pom.xml``. The workflow always starts from the
repository's default branch and opens or updates a pull request on
``maint/regenerate-example-models`` only after formatting and tests pass.

Configure these repository secrets:

* ``REPO_USER``: GitHub username with access to the template registry.
* ``REPO_TOKEN``: token with ``read:packages`` and private template access.
* ``PYANSYS_CI_BOT_TOKEN``: bot token with repository write and pull-request
  access. Using this token allows the generated pull request to trigger CI.

Formatting and validation
-------------------------

The template does not yet emit Ruff-compliant typing and metadata annotations
(``ansys/openapi-client-template#334``). The repository ignores ``UP045``
(``Optional`` annotations) and ``RUF012`` (mutable class metadata) only for
``tests/models/*.py`` so these generated annotations need no manual edits.
Formatting and other lint checks remain enabled. Apply the repository's
formatting and license-header hooks. The Ruff version is pinned only in
``.pre-commit-config.yaml``; its ``ruff-check`` hook applies automatic fixes:

.. code-block:: powershell

    uvx pre-commit run --files tests\models\__init__.py `
        tests\models\example_base_model.py tests\models\example_model.py `
        tests\models\example_exception.py tests\models\example_enum.py `
        tests\models\example_int_enum.py tests\models\example_model_with_enum.py
    uv run --frozen pytest -q tests --ignore=tests\integration

Run pre-commit again if the first pass modifies generated files. The second
pass must succeed before committing or opening a pull request.

Do not copy the generated package configuration or generated test suite over
this repository. Only the models and their package initializer are used here.
