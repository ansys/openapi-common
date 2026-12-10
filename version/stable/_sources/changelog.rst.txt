.. _ref_release_notes:

Release notes
#############

This document contains the release notes for the project.

See `CHANGELOG.md <https://github.com/ansys/openapi-common/blob/main/CHANGELOG.md>`_ for release notes for v2.3.0 and earlier.

.. vale off

.. towncrier release notes start

`2.5.1 <https://github.com/ansys/openapi-common/releases/tag/v2.5.1>`_ - December 10, 2026
==========================================================================================

.. tab-set::


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare release 2.5.1
          - `#1258 <https://github.com/ansys/openapi-common/pull/1258>`_


`2.5.0 <https://github.com/ansys/openapi-common/releases/tag/v2.5.0>`_ - December 09, 2026
==========================================================================================

.. tab-set::


  .. tab-item:: Added

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add upfront OIDC provider configuration via with_oidc()
          - `#1087 <https://github.com/ansys/openapi-common/pull/1087>`_

        * - Extract serializer and deserializer from ApiClient
          - `#1089 <https://github.com/ansys/openapi-common/pull/1089>`_

        * - Fix ruff 0.16.0 failures
          - `#1118 <https://github.com/ansys/openapi-common/pull/1118>`_


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Add default Content-Type when body is serialized to JSON
          - `#999 <https://github.com/ansys/openapi-common/pull/999>`_

        * - Fix tests when run with pytest 9.1
          - `#1086 <https://github.com/ansys/openapi-common/pull/1086>`_

        * - Fix CaseInsensitiveOrderedDict pop behavior with missing key and no default value
          - `#1119 <https://github.com/ansys/openapi-common/pull/1119>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: update CHANGELOG for v2.4.0
          - `#987 <https://github.com/ansys/openapi-common/pull/987>`_

        * - Update links in CHANGELOG.md
          - `#989 <https://github.com/ansys/openapi-common/pull/989>`_

        * - Chore: update CHANGELOG for v2.4.1
          - `#1185 <https://github.com/ansys/openapi-common/pull/1185>`_

        * - Chore: update CHANGELOG for v2.4.2
          - `#1245 <https://github.com/ansys/openapi-common/pull/1245>`_

        * - Remove spurious changelog fragment
          - `#1256 <https://github.com/ansys/openapi-common/pull/1256>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump version number on main branch
          - `#988 <https://github.com/ansys/openapi-common/pull/988>`_

        * - Fix mpypy 1.20.0 typehints
          - `#1029 <https://github.com/ansys/openapi-common/pull/1029>`_

        * - Require Python 3.12+
          - `#1201 <https://github.com/ansys/openapi-common/pull/1201>`_

        * - Add Python 3.15 support
          - `#1251 <https://github.com/ansys/openapi-common/pull/1251>`_

        * - Prepare 2.5.0 release
          - `#1254 <https://github.com/ansys/openapi-common/pull/1254>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Chore: Update missing or outdated files
          - `#1079 <https://github.com/ansys/openapi-common/pull/1079>`_, `#1128 <https://github.com/ansys/openapi-common/pull/1128>`_

        * - Update ansys actions to 10.3.6
          - `#1129 <https://github.com/ansys/openapi-common/pull/1129>`_

        * - Add dependency group to dependabot config
          - `#1156 <https://github.com/ansys/openapi-common/pull/1156>`_

        * - Update Docker image hashes in CI/CD workflow
          - `#1203 <https://github.com/ansys/openapi-common/pull/1203>`_

        * - Manually update setup-uv and ansys actions
          - `#1204 <https://github.com/ansys/openapi-common/pull/1204>`_

        * - Chore: add dependabot pre-commit configuration
          - `#1217 <https://github.com/ansys/openapi-common/pull/1217>`_

        * - Ci: Freeze hook versions in the \`\`.pre-commit-config.yaml\`\` file
          - `#1246 <https://github.com/ansys/openapi-common/pull/1246>`_

        * - Fix Kerberos test fixture under forkserver
          - `#1252 <https://github.com/ansys/openapi-common/pull/1252>`_

        * - Refresh test bindings and add manual regeneration workflow
          - `#1253 <https://github.com/ansys/openapi-common/pull/1253>`_


`2.4.2 <https://github.com/ansys/openapi-common/releases/tag/v2.4.2>`_ - November 26, 2026
==========================================================================================

.. tab-set::


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Revert PR 1179 configuration mutability changes and reduce it to IDP configuration
          - `#1238 <https://github.com/ansys/openapi-common/pull/1238>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare release 2.4.2
          - `#1244 <https://github.com/ansys/openapi-common/pull/1244>`_


`2.4.1 <https://github.com/ansys/openapi-common/releases/tag/v2.4.1>`_ - October 02, 2026
=========================================================================================

.. tab-set::


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Remove shared state between IdP and API sessions
          - `#1179 <https://github.com/ansys/openapi-common/pull/1179>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare release 2.4.1
          - `#1182 <https://github.com/ansys/openapi-common/pull/1182>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Bump PyPI publish action
          - `#1184 <https://github.com/ansys/openapi-common/pull/1184>`_


`2.4.0 <https://github.com/ansys/openapi-common/releases/tag/v2.4.0>`_ - March 04, 2026
=======================================================================================

.. tab-set::


  .. tab-item:: Fixed

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Improve session management when creating OIDC clients
          - `#849 <https://github.com/ansys/openapi-common/pull/849>`_

        * - Replace asserts with instance checks during deserialization
          - `#910 <https://github.com/ansys/openapi-common/pull/910>`_


  .. tab-item:: Dependencies

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Prepare for 2.4.0rc0 release
          - `#981 <https://github.com/ansys/openapi-common/pull/981>`_

        * - Prepare 2.4.0 release
          - `#986 <https://github.com/ansys/openapi-common/pull/986>`_


  .. tab-item:: Miscellaneous

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update lock file
          - `#830 <https://github.com/ansys/openapi-common/pull/830>`_

        * - Fix changelog fragments
          - `#979 <https://github.com/ansys/openapi-common/pull/979>`_


  .. tab-item:: Documentation

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Improve HTTPS CA documentation
          - `#792 <https://github.com/ansys/openapi-common/pull/792>`_

        * - Include changelog in documentation
          - `#800 <https://github.com/ansys/openapi-common/pull/800>`_

        * - Fix CA bundle example in User Guide
          - `#938 <https://github.com/ansys/openapi-common/pull/938>`_

        * - Rename fix changelog fragments
          - `#984 <https://github.com/ansys/openapi-common/pull/984>`_


  .. tab-item:: Maintenance

    .. list-table::
        :header-rows: 0
        :widths: auto

        * - Update CHANGELOG for v2.3.0
          - `#783 <https://github.com/ansys/openapi-common/pull/783>`_

        * - Generate provenance attestations
          - `#791 <https://github.com/ansys/openapi-common/pull/791>`_

        * - Use commit SHA to pin action versions
          - `#795 <https://github.com/ansys/openapi-common/pull/795>`_

        * - Bump version to 2.4.0
          - `#796 <https://github.com/ansys/openapi-common/pull/796>`_

        * - Set more restrictive workflow permissions
          - `#801 <https://github.com/ansys/openapi-common/pull/801>`_

        * - Add security.md file
          - `#831 <https://github.com/ansys/openapi-common/pull/831>`_

        * - Bump version to v2.4.0.dev0
          - `#834 <https://github.com/ansys/openapi-common/pull/834>`_

        * - Add write permissions for documentation publish jobs
          - `#835 <https://github.com/ansys/openapi-common/pull/835>`_

        * - Update CHANGELOG for v2.3.1
          - `#879 <https://github.com/ansys/openapi-common/pull/879>`_

        * - Update CHANGELOG for v2.3.2
          - `#882 <https://github.com/ansys/openapi-common/pull/882>`_

        * - Add workflow to check dependencies and action security
          - `#888 <https://github.com/ansys/openapi-common/pull/888>`_

        * - Implement zizmor recommendations
          - `#890 <https://github.com/ansys/openapi-common/pull/890>`_

        * - Fix dependabot auto-approve
          - `#899 <https://github.com/ansys/openapi-common/pull/899>`_

        * - Update missing or outdated files
          - `#920 <https://github.com/ansys/openapi-common/pull/920>`_

        * - Migrate from poetry to uv
          - `#936 <https://github.com/ansys/openapi-common/pull/936>`_

        * - Zizmor - Fix CI warnings with template injection and concurrency
          - `#939 <https://github.com/ansys/openapi-common/pull/939>`_

        * - Update Quoting in Dependabot Approval Workflow
          - `#942 <https://github.com/ansys/openapi-common/pull/942>`_

        * - Remove incorrect semver-patch-days entry in dependabot.yml
          - `#945 <https://github.com/ansys/openapi-common/pull/945>`_

        * - Remove unneeded dependabot_approve step
          - `#948 <https://github.com/ansys/openapi-common/pull/948>`_

        * - Use uv ecosystem in dependabot config
          - `#951 <https://github.com/ansys/openapi-common/pull/951>`_

        * - Add Python 3.14 support to CI/CD
          - `#955 <https://github.com/ansys/openapi-common/pull/955>`_

        * - Standardize uv usage
          - `#962 <https://github.com/ansys/openapi-common/pull/962>`_

        * - Update ansys/actions to v10.2.7
          - `#980 <https://github.com/ansys/openapi-common/pull/980>`_


.. vale on