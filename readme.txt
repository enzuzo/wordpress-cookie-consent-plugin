=== Enzuzo Cookie Consent ===
Contributors: enzuzo
Tags: banner, cookie consent, GDPR, CCPA, privacy
Requires at least: 6.7
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.1.2
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

Enzuzo Cookie Consent is a cookie consent manager that builds trust and keeps you compliant with global privacy laws such as GDPR and CCPA.

== Description ==

Empower your audience to take charge of their consent, preferences, and first-party data through a user-friendly, all-in-one portal. Comply with global privacy laws like **GDPR** & **CCPA**. 

For more information, visit: [Enzuzo Consent Management Software](https://www.enzuzo.com/consent-management-software).

== Installation ==

To install the plugin:

1. Upload the content of the plugin to the `/wp-content/plugins/` directory.
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Specify your **installation code snippet** from Enzuzo Dashboard or **account UUID** (looks like `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee`) and enable the banner in WordPress under **Settings** <span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji"><span aria-hidden="true" class="wp-exclude-emoji">→</span></span></span></span></span></span></span></span></span> **Enzuzo**.

== External services ==

This plugin interfaces with the Enzuzo CMP (Consent Management Platform), which is responsible for managing user consent for cookies and other tracking mechanisms. The plugin integrates with the Enzuzo service to provide cookie consent functionality, such as the cookie banner that prompts users for their consent.

The plugin itself does not send any data directly to external services. The CMP service captures user consent data as part of its compliance with consent management requirements.

This plugin and service is provided by "Enzuzo Inc.": [Terms of Service](https://www.enzuzo.com/terms-of-service), [Privacy Policy](https://www.enzuzo.com/privacy-policy)

== Frequently Asked Questions ==

= Do I need an account to use this plugin? =

Yes. An account is required to customize the plugin and to store and access consent logs, manage preferences, etc.

= Where do I find the installation code snippet or UUID? =

Once an account is created, you can find the installation code snippet or UUID under the following URL:
[https://app.enzuzo.com/settings/cookiebar/add-to-website](https://app.enzuzo.com/settings/cookiebar/add-to-website)

== Changelog ==

= 1.1.2 =
* Tested with WordPress 7.1 and PHP 8.6
* Fixed a notice on the Preview tab when WP_DEBUG is enabled
* Prefixed an internal function name to avoid conflicts with other plugins

= 1.1.1 =
* Bug Fixes

= 1.1.0 =
* Support for WP Consent API

= 1.0.8 =
* README.txt and assets updates

= 1.0.7 =
* Resolving issues

= 1.0.6 =
* Resolving issues

= 1.0.5 =
* rename github link

= 1.0.4 =
* Cosmetic updates

= 1.0.3 =
* Cosmetic updates

= 1.0.2 =
* Cosmetic updates

= 1.0.1 =
* Initial release.

== Upgrade Notice ==

= 1.0.0 =
Initial version.

== Credits ==

This plugin is loosely based on the excellent **Beautiful Taxonomy Filters** project available at:
[https://github.com/beautiful-taxonomy-filters/beautiful-taxonomy-filters](https://github.com/beautiful-taxonomy-filters/beautiful-taxonomy-filters).
