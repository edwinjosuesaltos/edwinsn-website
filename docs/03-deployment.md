# Application deployment

The reported production architecture uses OCI Linux hosting, Docker, Nginx Proxy Manager, WordPress and MariaDB. Public HTTPS terminates at the reverse proxy. WordPress communicates with MariaDB over an application network; the database has no published host port.

The deployment moved from a local staging URL to the public HTTPS domain. WordPress site URLs and selected stored content references were updated, followed by Elementor cache regeneration and functional checks.

Infrastructure configuration, credentials and recovery procedures are maintained separately. This document is descriptive, not a deployment recipe.
