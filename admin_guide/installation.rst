Installation
============

This guide is about installing a public CryptPad instance available on the internet. For instructions about installing and running a local development instance please see the :ref:`dev_guide`.

Prerequisites
-------------

Domains
~~~~~~~

2 domains or subdomains are needed to take full advantage of CryptPad’s security features. Please see the :ref:`domains <admin_domain_config>` section below for more details.

Hardware
~~~~~~~~

The development team uses and recommends the following hardware requirements as a minimum on the host machine:

-  Debian 13
-  2GB RAM
-  2 CPUs
-  20GB storage (depending on planned usage)

.. warning::
   CryptPad is engineered to maximise privacy, and to minimize the amount of useful information that can be gained even if the host machine is compromised. However it is up to the administrator(s) to ensure that the host machine is secure. The instructions for this are beyond the scope of this guide but best practices include:

   - Disabling password-based SSH access
   - Updating the operating system regularly with any security patches
   - Limiting the number of people who have server access
   - Avoiding insecure applications running in parallel on the same host
   - Updating CryptPad itself regularly

Software
~~~~~~~~

Before starting the installation, ensure the following software is installed:

-  Git

-  Node.js with NPM included (we use the `Active LTS <https://nodejs.org/en/about/previous-releases#looking-for-the-latest-release-of-a-version-branch>`__ version branch)

   -  Using `NVM <https://nodejs.org/en/download>`__ is recommended

- Docker engine (if using Docker, see :ref:`Install with Docker <admin_docker_install>`)

   - See `the official Docker installation guide <https://docs.docker.com/engine/install/debian/>`__

Install Cryptpad
----------------

.. _admin_recommended_install:

Recommended
~~~~~~~~~~~

.. note::

   The development team recommends creating a dedicated user to install and run CryptPad in production rather than using the root user.

Clone the `latest release <https://github.com/cryptpad/cryptpad/releases/latest>`__ of the CryptPad repository

.. code:: bash

   git clone -b 2026.10.2 --depth 1 https://github.com/cryptpad/cryptpad.git cryptpad

.. note::

   Please note that the version number can differ from |release| if the documentation is not up to date.

Move to the newly cloned repository

.. code:: bash

   cd cryptpad

Dependencies
""""""""""""

.. code:: bash

   npm ci
   npm run install:components

.. _admin_install_eurooffice:

Euro-Office (optional)
"""""""""""""""""""""

Euro-Office applications (Spreadsheet, Document, and Presentation) are not bundled with CryptPad anymore. You can install/update Euro-Office by running the installation script provided:

.. code:: bash

   ./install-office.sh

If you can not or do not want to use this script, it is also possible to :ref:`install Euro-Office manually <admin_install_eurooffice_manually>`.

Configuration
"""""""""""""

Copy the example configuration

.. code:: bash

   cp config/config.example.js config/config.js

Please read the configuration file, and modify variables as needed. The :ref:`domains <admin_domain_config>` are particularly important.

As part of the installation process, be sure to read :ref:`admin_customization` and to modify ``customize/application_config.js`` as some settings cannot be changed once user accounts have been created.

The server can now be started with

.. code:: bash

   node server

You will get as result an installation URL with a unique token for setting up your instance.

.. note::
   
   Don't use it just yet. Note it down, you'll need it later at the :ref:`admin_instance_setup`

The instance is now ready to run but cannot yet be accessed from the internet.

Regarding storage, data retention is set by default to:

- 90 days for documents not "pinned" by any registered user
- 15 days for deleted data that is first archived prior to final deletion
- 365 days for inactive accounts

You can also setup a dedicated cron job to run the ``scripts/evict-inactive.js`` script. Its purpose is to move all the users destroyed & inactive (according to the ``inactiveTime`` setttings) files to the archive directory.

.. note::

   Note that you'll need to set ``disableIntegratedEviction`` to ``true`` in that case.

Use the ``crontab -e`` command to set up a cron job, happening twice a month, starting on the first and 15th at 01h30:

.. code:: bash

   30 1 1,15 * * (cd cryptpad; node scripts/evict-inactive.js > /dev/null)

Then you'll likely want to do the same for ``scripts/evict-archived.js``. Which will clean the archive directory by permanently remove files that have been archived for more than ``archiveRetentionTime`` days.

Again, use the ``crontab -e`` command to set up a another cron job, starting on the 7th and 22th at 01h30:

.. code:: bash

   30 1 7,22 * * (cd cryptpad; node scripts/evict-archived.js > /dev/null)

Daemonization
"""""""""""""

In production you may want to run CryptPad as a daemon that restarts automatically.

Systemd
"""""""

To run CryptPad as a `systemd <https://www.freedesktop.org/software/systemd/man/systemd.service.html>`__ service, please follow the example `cryptpad.service <https://github.com/cryptpad/cryptpad/blob/main/docs/cryptpad.service>`__ file.

#.  Save the example as ``cryptpad.service`` in ``/etc/systemd/system/``
#.  Make necessary adjustments (e.g. user name, path, nodejs version)
#.  Enable the service at startup with ``systemctl enable cryptpad``.

Other ways of daemonizing nodejs applications include for example `foreverjs <https://github.com/foreversd/forever>`_ or `pm2 <https://pm2.keymetrics.io/>`_.

FreeBSD
"""""""

To run CryptPad as a `rc.d <https://man.freebsd.org/cgi/man.cgi?query=rc.d&sektion=8&n=1>`__ unit, please follow the example `rc.d-cryptpad <https://github.com/cryptpad/cryptpad/blob/main/docs/rc.d-cryptpad>`__ file.

#. Save the example as ``cryptpad`` in ``/usr/local/etc/rc.d/``
#. Make necessary adjustments (e.g. user name, path)
#. Enable the service at startup with ``service cryptpad enable``

.. _admin_docker_install:

Docker
~~~~~~

While we still prefer :ref:`the recommended installation method <admin_recommended_install>`, Docker is now officially supported.

We provide the following files in the CryptPad repository:

- ``.dockerignore`` is useful to remove parts of the repository from the image if you build it yourself (avoid making it use too much storage)
- ``Dockerfile`` is used to build the Docker image itself
- ``docker-entrypoint.sh`` prepares the container with custom configurations (domain names and build static assets)
- ``docker-compose.yml`` is used to configure and create a container using the image and keep it running

CryptPad publishes docker images for its releases. You can find them on `Docker Hub <https://hub.docker.com/r/cryptpad/cryptpad/tags>`__. These images can be used directly from the ``docker-compose.yml`` file ``image`` parameter:

- ``cryptpad/version-X.x.z`` matches the official releases made on `GitHub <https://github.com/cryptpad/cryptpad/releases>`__
- ``cryptpad/latest`` is the latest one published with the versioning scheme

To install an image, you can follow the following steps:

#. Get our ``docker-compose.yml`` base from the `CryptPad repository <https://raw.githubusercontent.com/cryptpad/cryptpad/refs/heads/main/docker-compose.yml>`__

#. Modify ``docker-compose.yml`` with your own values

   - ``CPAD_MAIN_DOMAIN``: The main domain with the protocol and without trailing slash (for instance ``https://cryptpad.example.com``). See :ref:`domains <admin_domain_config>` for more details
   - ``CPAD_SANDBOX_DOMAIN``: The sandbox domain, with the same syntax as above (for instance ``https://sandbox.example.com``)
   - ``CPAD_INSTALL_OFFICE``: Uncomment this line to install our office applications (document, spreadsheet and presentation). It may take a few minutes the first time and requires you to accept the licence of office applications.

#. By default, CryptPad docker container runs as user and group ``4001``. It requires you to create the folders and set appropriate permissions

   .. code:: bash

      mkdir -p data/{blob,block,data,files} customize onlyoffice-{dist,conf} config
      sudo chown -R 4001:4001 data customize onlyoffice-{dist,conf} config

#. Run the container with Docker Compose

   .. code:: docker

      docker compose up -d

#. Get the installation URL from the logs

   .. code:: docker

      docker compose logs

Running the container also creates configuration files ``config.js`` and ``infra.js`` in the ``config/`` directory if they don’t exist yet.
Note that you'll still need to follow the :ref:`CryptPad configuration steps <admin_cryptpad_config>` except for the :ref:`domain <admin_domain_config>` part that is handled by docker compose.
For further customization, you can follow the :ref:`Instance customization guide <admin_customization>`.


.. note::
   You can also build your own docker image with the following command:

   .. code:: docker

      docker build -t cryptpad/cryptpad:local-latest .
   Then, change the value of the ``image`` parameter in ``docker-compose.yml`` to ``cryptpad/cryptpad:local-latest``.

.. _admin_install_eurooffice_manually:

Install Euro-Office manually
~~~~~~~~~~~~~~~~~~~~~~~~~~~

It is easier to use the :ref:`script <admin_install_eurooffice>` to install Euro-Office. However, it is also possible to install Euro-Office manually.

For the first installation you need to clone `onlyoffice-builds` into your `cryptpad` folder:

.. code:: bash

   git clone --bare https://github.com/cryptpad/onlyoffice-builds.git

After that, you can check out the different OnlyOffice versions CryptPad uses:

.. code:: bash

   git worktree add www/common/onlyoffice/dist/v1 4f370beb
   git worktree add www/common/onlyoffice/dist/v2b d9da72fd
   git worktree add www/common/onlyoffice/dist/v4 6ebc6938
   git worktree add www/common/onlyoffice/dist/v5 88a356f0
   git worktree add www/common/onlyoffice/dist/v6 abd8a309
   git worktree add www/common/onlyoffice/dist/v7 9d8b914a

To install x2t, needed for document conversions, you should download `x2t.zip` from https://github.com/cryptpad/onlyoffice-x2t-wasm/releases, and extract its contents into `www/common/onlyoffice/dist/x2t/`.

If you want to upgrade OnlyOffice, you need to update the `onlyoffice-builds` repository. Call this inside the `onlyoffice-builds/` folder:

.. code:: bash

   git fetch --all

After that, you can update the different OnlyOffice versions. Check https://github.com/cryptpad/cryptpad/blob/staging/install-onlyoffice.sh#L31, if the commit hash of a version has changed. If it has changed, check out the updated commit hash. For example:

.. code:: bash

   cd www/common/onlyoffice/dist/v7
   git checkout 9d8b914a

.. _admin_domain_config:

Domains
-------

You need two domains to take full advantage of CryptPad’s security features.

1. The main domain on which users access your instance
2. A “sandbox” domain or subdomain to which a set of restrictive Content-Security Policy headers are applied

.. warning::

   Using CryptPad in production without the sandboxing system may put users’ information at risk.

The intent of this system is to limit the risk of Cross-Site Scripting (XSS) vulnerabilities allowing attackers to leak user data. Sensitive computation (like the processing of cryptographic keys) is handled on the main domain, while the user-interface is implemented on the sandbox domain.

The `example Nginx configuration <https://github.com/cryptpad/cryptpad/blob/main/docs/example.nginx.conf>`__ file includes the relevant entries to enable the sandboxing system, however, you must configure your instance correctly for it to be effective. You will need:

1. two domains or subdomains
2. to include both domains in ``cryptpad/config/config.js`` as described in :ref:`admin_cryptpad_config`
3. to generate one TLS certificate that covers both domains. The development team uses `acme.sh <https://acme.sh/>`__ and this is reflected in the example config.
4. to correctly assign both domains and certificates to the `example Nginx configuration <https://github.com/cryptpad/cryptpad/blob/main/docs/example.nginx.conf>`__

.. note::
   
   Thanks to community contributions, example configuration files for other reverse proxies than Nginx are also available in the `docs/community <https://github.com/cryptpad/cryptpad/tree/main/docs/community>`__ folder. Please be aware that those are only community supported and not officialy endorsed by the development team.

Install and configure Nginx
---------------------------

CryptPad’s application server handles active connections via websocket and serves static assets (HTML, Javascript, CSS, etc.). This basic configuration is designed to be very easy to configure for small to midsize instances (up to 3000 concurrent users). In a more demanding environment, the development team recommends `Nginx <https://nginx.org/en/linux_packages.html#Debian>`__ with our `advanced example configuration <https://github.com/cryptpad/cryptpad/blob/main/docs/example-advanced.nginx.conf>`__ for the following reasons:

1. Scale to many more users by serving static content with a dedicated web-server instead of the NodeJS web-server that is built-in
2. Allow the application server to focus exclusively on handling websocket connections

.. warning::

   CryptPad cannot run in a subfolder. Make sure you configure your server to access it through the root domain or a subdomain.

Note that the version of Nginx distributed by your operating system may not support websockets. We recommend and only support `Nginx stable <https://nginx.org/en/download.html>`__.

To configure Nginx for CryptPad:

1. Copy the example config file so that it is used/imported by the main Nginx config, for example by placing it in ``/etc/nginx/conf.d/cryptpad.conf``

   - `Basic example <https://github.com/cryptpad/cryptpad/blob/main/docs/example.nginx.conf>`__ for small and midsize instances, where everything is processed by NodeJS
   - `Advanced example <https://github.com/cryptpad/cryptpad/blob/main/docs/example-advanced.nginx.conf>`__ for big instances, where Nginx handle static content and only websocket connections are processed by NodeJS

2. Edit the configuration file with the correct domains and paths to certificates.
3. Run ``openssl dhparam -out /etc/nginx/dhparam.pem 4096`` if you haven’t done so already on the host machine.

Static assets and pages such as ``https://cryptpad.yourdomain.com/index.html`` should now be accessible at the main domain.

.. _admin_cryptpad_config:

Configure CryptPad
------------------

To finalise the installation, ensure ``cryptpad/config/config.js``
contains at least:

-  The correct domains:

   -  The main domain in place of:

      .. code:: javascript

         httpUnsafeOrigin: 'http://localhost:3000',

   -  The Sandbox domain in place of:

      .. code:: javascript

         httpSafeOrigin: "https://some-other-domain.xyz",


It is strongly recommended to set a login salt before users create accounts on your instance. This makes it more difficult for attackers to use rainbow tables or reuse credentials from other CryptPad instances.

.. warning::
    The login salt can only be set when first creating your CryptPad instance.
    **Changing it later will break logins for all existing users.**

Create ``customize/application_config.js`` file (see :ref:`admin_application_config`) and add the following configuration, replacing the preset value with a random string of your choice:

Generate a random 32 character string:

.. code:: bash

    openssl rand -hex 32

Then add the following to ``customize/application_config.js``:

.. code:: javascript

    AppConfig.loginSalt = '<RANDOM-SALT>';

You may also want to increase the minimum password length by adding:

.. code:: javascript

    AppConfig.minimumPasswordLength = 8;

.. _admin_instance_setup:

Setup your instance
~~~~~~~~~~~~~~~~~~~

Once CryptPad is installed, use the URL with the token generated when you ran the server for the first time to start the onboarding workflow.

First, create your administrator account.

.. image:: /images/instance_setup_admin.png
   :class: screenshot

Then you can add a logo of your choice (200KB maximum size), change the instance title, description and choose an accent color.

.. image:: /images/instance_setup_customize.png
   :class: screenshot

The next step is about chosing the applications to enable (all by default).

.. image:: /images/instance_setup_apps.png
   :class: screenshot

The last step let you enable two options:

- Mandatory Two-Factor Authentication
- Close registration

.. image:: /images/instance_setup_options.png
   :class: screenshot

.. note::

   All these options can be changed later on in the administration panel.

.. _admin_adminusers:

Add other administrators
~~~~~~~~~~~~~~~~~~~~~~~~

To make an account instance administrator:

1. Copy their public key found in **User Menu** (avatar at the top right) > **Settings** > **Account** > **Public Signing Key**
2. Paste this key in ``cryptpad/config/config.js`` in the following array (uncomment and replace the placeholder):

.. code:: javascript

   adminKeys: [
           "[cryptpad-user1@my.awesome.website/YZgXQxKR0Rcb6r6CmxHPdAGLVludrAF2lEnkbx1vVOo=]",
   ],

3. Restart CryptPad

.. warning::

   This method to manage administrators is deprecated in favor of the :ref:`administration panel <admin_admins>`.

.. _admin_support_mailbox:

Configure support help-desk
~~~~~~~~~~~~~~~~~~~~~~~~~~~

The support help-desk can be configured from the :ref:`admin_panel`.

#. With an instance administrator account, visit the ``/admin/#support`` page
#. ``Click`` **INITIALIZE HELP-DESK ON THIS INSTANCE**
#. The help-desk is now active

To add other people to the instance support team:

#. Add them to your contact list
#. Choose from the list shown below
#. ``Click`` **ADD**

To remove someone from the instance support team, simply ``click`` the cross at the end left of their display name.

.. _configure_open_graph:

Build static pages & Open Graph metadata
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To build some of CryptPad static pages & enable social media link previews, run the following command:

.. code:: bash

    npm run build

This creates an ``index.html`` page for each application in the ``customize/www`` directory. It is **not recommended to perform manual modifications on these pages** as they will be overridden the next time ``npm run build`` is run.

To modify the preview images please see :ref:`preview_images`

.. note::

    Updating to a newer version of the software in the future without re-running this command may result in outdated code.

.. _admin_change_crypto:

Change the server’s cryptography library (optional)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In CryptPad, the server and client use the same cryptography library called `TweetNaCl <https://github.com/dchest/tweetnacl-js>`__.
This choice was made to keep the codebase simple, and to avoid introducing extra dependencies. However, this design shows its limitation on large-scale instances where the server-side cryptographic operations can be costly, thus slowing down the server.

To alleviate this issue, CryptPad plugins can be used to replace the server's cryptographic library with a more computationally efficient one. For example, the flagship instance `CryptPad.fr <https://cryptpad.fr/>`__ uses the `Sodium library <https://github.com/holepunchto/sodium-native>`__ through our `CryptPad Sodium plugin <https://github.com/cryptpad/cryptpad-sodium-plugin>`__. To install it, first download the plugin in the right location. Starting from the root of your CryptPad instance, do the following:

.. code:: bash

   cd lib/plugins
   git clone https://github.com/cryptpad/cryptpad-sodium-plugin sodium

Then, install its dependencies:

.. code:: bash

   cd sodium/
   npm ci

Finally, restart your CryptPad server. It should now be using *Sodium* on the server.

Diagnostics
~~~~~~~~~~~

CryptPad provides a diagnostics page that runs instance configuration tests. Visit ``https://cryptpad.yourdomain.com/checkup/`` after completing all of the steps above to ensure everything is correctly configured.

Support
~~~~~~~

The development team is available to provide paid support contracts (see our `pricing page <https://cryptpad.org/pricing/>`__), otherwise, requests for assistance can be directed to the community.

We recommend you to go over our `forum <https://forum.cryptpad.org>`_ and or `admins Matrix channel <https://matrix.to/#/#cryptpad-admins:matrix.xwiki.com>`_.

Note that community support is provided by volunteers, please be aware of what you are asking of them and respect `our Code of Conduct <https://github.com/cryptpad/cryptpad/blob/main/CODE_OF_CONDUCT.md>`_ at all time.
