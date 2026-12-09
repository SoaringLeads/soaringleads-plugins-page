# Changelog

## 1.1.3 (Unreleased)

- Each plugin must now load the package with `require_once __DIR__ . '/vendor/soaringleads/plugins-page/bootstrap.php';` in its main file. Composer no longer loads it: it included only the first plugin's copy, so the newest copy on a site could lose to an older one.
- "Install free" opens the plugin's WordPress.org details (description, screenshots, changelog) in a window over the page, with WordPress's "Install Now" button, instead of the "Add Plugins" search.

## 1.1.2 (Unreleased)

- Shop managers see the "SoaringLeads" menu and plugins page too (capability `manage_woocommerce`, or `manage_options` for administrators on sites without WooCommerce's capabilities). The install and activate buttons still only show for users allowed to install or activate plugins.

## 1.1.1 (2026-12-08)

- "Install free" opens the plugin in WordPress's "Add Plugins" search instead of installing it right away.
- Kikote's WordPress.org slug was wrong in the plugin list, so its "Install free" button pointed at a plugin that doesn't exist.

## 1.1.0 (2026-12-08)

- `Page::renderCards()` outputs only the plugin cards, so a plugin can show them on its own screens. It can leave out plugins by key (e.g. the plugin itself).

## 1.0.0 (2026-12-08)

- The "SoaringLeads" menu and plugins page, moved out of the plugins into one package: a card per plugin (Kikote, Chwazi, Printus, Noukontan) with its banner, whether it's on the site, its free and PRO features or add-ons, and buttons to install, activate, upgrade or open its settings.
- Banners for each plugin, with right-to-left versions used on RTL sites.
