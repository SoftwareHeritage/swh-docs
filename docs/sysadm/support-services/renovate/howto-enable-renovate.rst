.. _howto-enable-renovate:

.. admonition:: Intended audience
   :class: important

   sysadm staff members


How to Enable Renovate for a Project
====================================

Overview
--------

The purpose of this documentation is to explain how to enable Renovate for a Software Heritage (SWH) repository and configure it to automatically merge the pull requests (PRs) it creates when updates are available.

The process consists of the following steps:

1. Configure Renovate for the target project.
2. Grant Renovate the required GitLab permissions to merge pull requests.
3. Add the project to Renovate's repository scanning list.
4. Test and verify the configuration.

1. Configure Renovate for the Target Project
--------------------------------------------

At the root of the repository, in the default branch, you want Renovate to scan, create a configuration file named ``renovate.json``.

This file defines the dependency managers, update detection rules, pull request behavior, and automerge policies that Renovate will apply to the project.

Below is an example configuration that:

* Enables the Dependency Dashboard.
* Scans Helm values files to detect version updates.
* Restricts scanning to ``values.yaml`` files.
* Creates pull requests for detected updates.
* Automatically merges eligible pull requests.

Example ``renovate.json`` (see the `renovate documentation page <https://docs.renovatebot.com/configuration-options/>`_ for configuration details):

.. code-block:: json

   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "dependencyDashboard": true,
     "automerge": true,
     "draftPR": false,
     "separateMajorMinor": true,
     "separateMinorPatch": false,
     "separateMultipleMajor": false,
     "separateMultipleMinor": true,
     "useBaseBranchConfig": "merge",
     "rebaseWhen": "behind",
     "enabledManagers": [
       "helm-values"
     ],
     "helm-values": {
       "enabled": true
     },
     "includePaths": [
       "values.yaml"
     ],
     "packageRules": [
       {
         "matchManagers": [
           "helm-values"
         ],
         "automerge": true,
         "semanticCommitScope": "helm",
         "groupName": null
       }
     ]
   }

In this example, the ``helm-values`` manager is used to detect version updates in Helm values files. The ``semanticCommitScope`` parameter sets the commit scope to ``helm``.

.. note::

   Adjust ``includePaths`` to match the actual location and naming of the Helm values files in your repository.

2. Grant Renovate the Required GitLab Permissions
-------------------------------------------------

.. warning::

   Setting ``automerge`` to ``true`` in ``renovate.json`` is not sufficient to guarantee that pull requests will be merged automatically. Renovate must also have the necessary permissions in GitLab. Without these permissions, Renovate may create update branches and pull requests, but the merge will not be completed automatically.

To allow ``Renovate_bot`` to merge its pull requests, update the repository permissions in GitLab.

2.1. Configure Protected Branch Permissions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Go to the project's `Repository Settings - Protected Branches <https://gitlab.softwareheritage.org/swh/infra/swh-static-websites/-/settings/repository#js-protected-branches-settings>`_.

For the relevant protected branch, make sure that the ``Renovate_bot`` user has the following permissions:

* ``Allow to merge``
* ``Allow push and merge``

These permissions allow Renovate to push changes and merge its pull requests into the protected branch.

2.2. Configure the Appropriate GitLab Role
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In the same protected branch settings, make sure that the GitLab role associated with ``Renovate_bot`` is also allowed to merge and push.

For Software Heritage, the relevant role is:

* ``Developers``

Make sure that this role is included in the branch protection rules and has the required permissions.

3. Add the Project to Renovate's Repository Scanning List
---------------------------------------------------------

The first step is to add the target project's repository path to the list of repositories monitored by Renovate.

To do so, edit the following file:

.. code-block:: text

   swh-charts/cluster-components/values/admin-rke2.yaml

Add the repository path to the ``repositories`` list under the ``renovate`` configuration.

Example:

.. code-block:: yaml

  renovate:
    enabled: true
    # Name of the Kubernetes Secret containing sensitive variables
    secretName: renovate-cronjob-secret
    gitlabEndpoint: https://gitlab.softwareheritage.org/api/v4
    cachedir:
      enabled: true
    # Where is stored the centralized renovate configuration
    renovateExtends: "local>swh/infra/sysadm-environment:renovate.json"
    # Renovate cronjob instances
    deployments:
      docker-apps:
        schedule: "@weekly"
        # Repositories to scan for updates
        repositories:
          - swh/infra/swh-apps
      helm-apps:
        schedule: "*/15 * * * *"
        # Repositories to scan for updates
        repositories:
          - swh/infra/ci-cd/swh-charts
          - swh/devel/swh-osporadar-deployment
          - swh/infra/swh-static-websites


Make sure to use the correct GitLab repository path, without including the GitLab instance URL.

4. Test and Verify the Configuration
-------------------------------------

Once all the previous steps have been completed, verify that Renovate can successfully detect the repository, identify available updates, create pull requests, and merge them automatically.

Follow these steps:

1. **Manually trigger the Renovate CronJob:** Run the Renovate CronJob in the ``archive-staging-rke2`` Kubernetes cluster to avoid waiting for the next scheduled execution.

2. **Check the Job logs:** Inspect the logs of the resulting Kubernetes Job and verify that the target repository is detected and processed successfully.

3. **Verify the Dependency Dashboard:** Check that Renovate has created or updated the ``Dependency Dashboard`` issue in the target GitLab repository.

4. **Verify pull request creation:** Make sure Renovate creates pull requests for the dependencies that have available updates.

5. **Verify automatic merging:** Check whether the eligible pull requests are automatically merged once the Renovate execution has completed.