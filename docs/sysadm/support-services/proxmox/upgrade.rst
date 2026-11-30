.. _proxmox_upgrade:

.. admonition:: Intended audience
   :class: important

   sysadm staff members

Proxmox VE Upgrade: Version 8 to Version 9
==========================================

Prerequisites
-------------

Before starting the upgrade, make sure all prerequisites have been met.

1. Check IPMI availability
~~~~~~~~~~~~~~~~~~~~~~~~~~

Ensure that the IPMI interfaces of all Proxmox clusters listed below are reachable and operational:

- Branly
- Chaillot
- MuCEM
- Uffizi

2. Migrate instances and check Ceph health
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Select the first cluster to upgrade.

Before proceeding, migrate all running instances from the selected cluster to one of the remaining clusters.

If necessary, shut down instances that can safely remain offline during the maintenance window, provided this has no operational impact.

Before migrating any instance, make sure to stop the Puppet agent to prevent unwanted configuration changes during the maintenance process.

Additionally:

- Check the overall Ceph cluster health.
- Review any existing warnings or error messages.
- Make sure there are no outstanding issues that could affect the upgrade.
- Resolve any identified issues before proceeding.

3. Review the official documentation
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before starting the upgrade, carefully review the official Proxmox VE documentation.

Pay particular attention to any changes, breaking changes, additional requirements, or manual actions introduced in Proxmox VE 9.

Make sure to identify any potential impact on the existing infrastructure before proceeding.

Upgrade Procedure
-----------------

The complete upgrade procedure is documented in the official Proxmox VE documentation:

`Upgrade from Proxmox VE 8 to 9 <https://pve.proxmox.com/wiki/Upgrade_from_8_to_9>`_

Follow the steps below on each Proxmox node.

1. Run the pre-upgrade checker
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Execute the ``pve8to9`` checklist script to identify potential issues, warnings, and required actions before upgrading:

.. code-block:: bash

   pve8to9 --full

.. warning::

   The **pve8to9** script provided by Proxmox for this upgrade from 8 to 9, may change during the next upgrade and need to be checked.

Review the output carefully and address any reported issues before proceeding.

2. Update the current system
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Make sure the existing Proxmox VE 8 installation is fully up to date:

.. code-block:: bash

   apt update
   apt dist-upgrade
   pveversion

Check the installed Proxmox VE version before continuing.

3. Update Debian APT repositories
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Update the Debian base repositories from ``bookworm`` to ``trixie``:

.. code-block:: bash

   sed -i 's/bookworm/trixie/g' /etc/apt/sources.list

4. Configure the Proxmox VE 9 repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Add the Proxmox VE 9 package repository:

.. code-block:: bash

   cat > /etc/apt/sources.list.d/proxmox.sources << EOF
   Types: deb
   URIs: http://download.proxmox.com/debian/pve
   Suites: trixie
   Components: pve-no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   EOF

5. Update the Ceph repository
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Update the Ceph package repository to use the appropriate Ceph Squid repository for Debian Trixie:

.. code-block:: bash

   cat > /etc/apt/sources.list.d/ceph.sources << EOF
   Types: deb
   URIs: http://download.proxmox.com/debian/ceph-squid
   Suites: trixie
   Components: no-subscription
   Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
   EOF

6. Upgrade the system
~~~~~~~~~~~~~~~~~~~~~

Refresh the APT package index and start the distribution upgrade:

.. code-block:: bash

   apt update
   apt dist-upgrade

.. warning::

   During the upgrade process, carefully review all prompts and messages.

   Refer to the official Proxmox documentation whenever additional actions are requested, particularly when dealing with:

   - Configuration file changes.
   - Package installation or removal.
   - Services that need to be stopped or restarted.
   - Manual intervention or configuration adjustments.

7. Validate the upgrade and reboot
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Once the ``apt dist-upgrade`` command has completed successfully:

1. Run the pre-upgrade checker again to verify that no outstanding issues remain:

   .. code-block:: bash

      pve8to9 --full

2. Review the output and make sure there are no remaining critical issues.

3. Reboot the Proxmox node to load the new Proxmox VE 9 kernel:

   .. code-block:: bash

      reboot

4. Once the node is back online, verify that:

   - The Proxmox VE version is correct.
   - All expected services are running.
   - The Ceph cluster is healthy.
   - No unexpected warnings or errors are reported.

5. Once everything has been validated, proceed with the next cluster.


Post upgrade checks
-------------------

.. note::

   The following `reference ticket <https://gitlab.softwareheritage.org/swh/infra/sysadm-environment/-/work_items/5987>`_
   provides a detailed overview of the upgrade procedure, including the steps
   performed and any issues encountered during the process.

* Migrate all previously relocated instances back to their original nodes.

* Verify that all instances are running correctly on the newly upgraded node
  and remain reachable.

* Check Ceph storage for any errors or warnings that need to be addressed
  before proceeding with the upgrade of another node.

* Re-enable the Puppet agent.

* Check for any remaining warnings or errors using the following command:

  .. code-block:: bash

     pve8to9 | grep -i warn

.. warning::

   A DNS service issue may occur after the upgrade. This issue has already
   been identified and documented in the reference GitLab ticket.

   Refer to the upstream upgrade procedure documentation for further details and troubleshooting instructions
   if this issue occurs.
