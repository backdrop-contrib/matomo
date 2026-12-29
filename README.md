# Matomo Analytics

Adds the Matomo tracking system to your website.

[Matomo](https://matomo.org/) is an Open Source analytics tool to track
website traffic.

This module is compatible with Matomo 3.x, 4.x and 5.x.

## Requirements

* Matomo installation
* Matomo website account


## Installation

- Install this module using the official [Backdrop CMS instructions](https://backdropcms.org/guide/modules)

## Usage

At `admin/config/system/matomo`, enter your Matomo website ID and the
URL of the directory that contains `matomo.js` and `matomo.php`.

- For a separate Matomo server, enter the full URL including the scheme
  and domain, for example `https://analytics.example.com/`.
- On the same domain, you can use a path such as `/matomo/`. The leading
  slash refers to the web server root, even if Backdrop is in a subdirectory.

Use HTTPS whenever possible. A site using HTTPS cannot load Matomo over
HTTP. An HTTP site can use either protocol.

When upgrading, run the database updates. The module uses the previous
Matomo HTTPS URL if set and otherwise keeps the Matomo HTTP URL.

Select the roles you would like to track. To confirm tracking is enabled,
view the page source as a user with one of those roles and look for the
Matomo tracking code.

## Custom variables

One example for custom variables tracking is the "User roles" tracking. Enter
the below configuration data into the custom variables settings form under
admin/config/system/matomo.

Slot: 1
Name: User roles
Value: [current-user:matomo-role-names]
Scope: Visitor

Slot: 1
Name: User ids
Value: [current-user:matomo-role-ids]
Scope: Visitor

More details about custom variables can be found in the Matomo API documentation
at https://matomo.org/docs/javascript-tracking/#toc-custom-variables.


## Advanced Settings

You can include additional JavaScript snippets in the advanced
textarea. These can be found on various blog posts, or on the
official Matomo pages.

An example for "Code snippet (before)": `_paq.push(['disableCookies']);`
This disables all tracking cookies for Matomo (GDPR, to avoid the necessity of a
 cookie consent banner).

To speed up page loading you may also cache the matomo.js
file locally. You need to make sure the site file system is in public
download mode.

## Issues

Bugs and Feature requests should be reported in the [Issue Queue](https://github.com/backdrop-contrib/matomo/issues)

## Current Maintainers

- Joseph Flatt (https://github.com/hosef)
- indigoxela (https://github.com/indigoxela)

## Credits

- Ported to Backdrop CMS by Joseph Flatt (https://github.com/hosef).
- Maintained for Drupal by Alexander Hass (https://www.drupal.org/u/hass).
- Initial Drupal development by Alexander Hass (https://www.drupal.org/u/hass).

## License

This project is GPL v2 software. See the LICENSE.txt file in this directory for
complete text.
