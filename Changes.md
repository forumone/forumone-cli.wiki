# 1.1.0

Added a `cap:stage` command to interact with `generator-web-starter`'s Capistrano stage creation functionality.

# 1.0.2

On Windows, the `$SSH_AUTH_SOCK` variable is rewritten to a more *nix-friendly version. This addresses an issue where, e.g., drush containers could not be started due to a bind mount containing a drive letter.

# 1.0.1

The `theme:build` and `theme:watch` commands have been deprecated. Projects using these commands to manage their theme builds should read the [migration guide](https://github.com/forumone/generator-web-starter/wiki/Gesso-2.x-Container-Migration) in `generator-web-starter`.

These commands existed when it was possible to split PHP and Node.js from each other for theme builds. Gesso 2.x used the PHP edition of Pattern Lab, which is now unmaintained. Gesso 3.x requires PHP and Node to be available at the same time to render Twig templates, so `generator-web-starter` outputs a custom-built theme container, eliminating the need for the `theme` topic. In order to reduce the maintenance burden (the theme commands are somewhat buggy), we will require that 2.x projects migrate to a 3.x-compatible structure.

# 1.0.0

Initial release.