=== eHowMe Image Optimizer ===
Contributors: angkul
Tags: webp, avif, image optimization, performance
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.1
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Serves AVIF/WebP versions of your images. Originals and image URLs stay the same.

== Description ==

eHowMe Image Optimizer makes the images on a WordPress site lighter. Each browser gets the smallest format it supports: AVIF, then WebP, then the original.

Thai manual with screenshots: https://www.ehowme.com/ehowme-image-optimizer/docs/

**Features**

* AVIF and WebP copies of JPEG and PNG, and AVIF copies of WebP uploads
* Originals are never changed. Turn the plugin off and the site serves them again
* No URL changes, so Elementor CSS backgrounds are covered too
* Conversion runs on the eHowMe worker server, not on your hosting
* New uploads are converted automatically, or in bulk when you choose
* Per-image control in the Media Library: re-optimize or exclude
* Compression level, extra folders, maximum size and small-thumbnail options
* Import of copies already made by Converter for Media
* WP-CLI commands

The site needs an access token from eHowMe. It only works on the domain it was issued for. Images are downloaded by the worker to be converted, and the copies are stored on your hosting.

== Installation ==

1. Ask eHowMe for an access token on LINE: https://lin.ee/WsBpuiu
2. Install and activate the plugin.
3. Go to Media → Image Optimizer, paste the token under Connection and press Connect.
4. Press Start bulk optimization to convert the images already in the library.

== Frequently Asked Questions ==

= Do I need a token? =
Yes. Without one nothing is converted and the site keeps serving the originals.

= Will my images look worse? =
The Balanced setting is hard to tell apart from the original. Use High quality for photography, or exclude single images.

= What happens if a copy is larger than the original? =
It is not used. The original is served instead.

= Does it work with free Cloudflare? =
Yes, with Bot Fight Mode off. See Advanced Settings → Firewall & bot protection.

= Does it work on nginx? =
Yes, but the rules from Advanced Settings must be added to the server configuration by hand.

= Can I switch from Converter for Media? =
Yes. Deactivate it but do not delete it, import its copies under Media → Image Optimizer, then delete it.

== Screenshots ==

1. Bulk optimization: progress and space saved
2. Formats, compression and folders
3. Savings per image in the Media Library

== Dashboard (Media > Image Optimizer) ==

* Bulk optimization: progress, savings and a list of sources; converts everything
  not optimized yet, or everything again ("Convert optimized images again").
  Stop takes the waiting images out of the queue (the ones being converted finish).
  Each count (in queue, not optimized yet, failed, excluded) opens the Media Library
  filtered to that state; the list view also has an "optimization state" dropdown.
* When the worker moves to a new address, "Check connection" switches to it by
  itself (the new address must accept this site's token).
* Image formats: AVIF and/or WebP.
* Conversion strategy: Smallest files / Balanced / High quality / Custom quality.
* Folders: the Media Library always; optionally other images in uploads (Elementor
  thumbnails...), themes, plugins, NextGEN gallery, wp-content/cache.
  Copies of folder images go to wp-content/uploads-optimized/@<folder>/.
* Maximum image size: scales large images down in the copies (originals untouched).
* New images: convert automatically after upload, or wait for bulk optimization.
* Advanced: CDN that varies by Accept (Cloudflare Pro+ "Vary for Images", BunnyCDN).

== Switching from Converter for Media ==

The copies Converter for Media already made can be moved over, so the library does
not have to be converted again:
1. Deactivate Converter for Media (do NOT delete it yet: deleting it removes
   wp-content/uploads-webpc).
2. Media > Image Optimizer > "Import from Converter for Media" (or wp ehio import).
   Copies are moved into wp-content/uploads-optimized; images with every enabled
   format are marked optimized, images missing a format are queued.
3. Delete Converter for Media.

== Firewalls and bot protection ==

The worker reaches the site from a server. If Cloudflare, the host or a security plugin
blocks it (worker dashboard shows HTTP 403/429 or "Blocked by Cloudflare"), let
/wp-json/ehio/ and ?ehio=src through. Exact steps are in Advanced Settings > Firewall.
Cloudflare Bot Fight Mode (free plan) cannot be skipped by a rule; keep it off.

== Connect ==

1. Worker dashboard (https://img.ehowme.com/) > Add site > copy the token (ehio_...).
   The plugin zip can be downloaded from the same dashboard.
2. Media > Image Optimizer > paste the token > Connect.
   The plugin checks the token with the worker; the token only works on the domain it
   was issued for.
3. Queue images not yet optimized, to convert the existing library.

Connection states shown on the settings page: Connected, Disabled by the worker,
Token revoked (paste the new one), Wrong site, Worker unreachable, Not connected.

== How it works ==

1. Uploading, editing or regenerating an image marks the attachment "pending".
   When connected, the site sends a signed wake-up ping to the worker.
2. The worker pulls jobs from GET /wp-json/ehio/v1/queue (HMAC-signed), downloads the
   originals, converts them, and uploads only results smaller than the original to
   POST /wp-json/ehio/v1/result. It then reports POST /wp-json/ehio/v1/complete.
3. Files are stored in wp-content/uploads-optimized/<same path>.jpg.avif / .jpg.webp.
4. Rules in wp-content/uploads/.htaccess serve AVIF, then WebP, then the original,
   based on the browser's Accept header, with "Vary: Accept". Page HTML is not changed,
   so Elementor CSS background images are covered too.

WebP uploads get an AVIF copy only: browsers with AVIF support receive the AVIF, all
others the original WebP. Animated WebP files are left as they are.

Deactivating the plugin removes the rules: the site immediately serves originals again.
Deleting an image (or a size) deletes its converted copies.

== Admin ==

Media > Image Optimizer: connection (token, Check connection, Disconnect), queue
status, queue existing images, retry failures, formats/quality, .htaccess status and
an nginx snippet. A notice is shown on every admin page while the site is not connected.

Media Library (list view column, and the attachment details in grid view):
status, size saved per format, per-size details, and two actions:
* Re-optimize now: convert this image again right away.
* Exclude: delete its AVIF/WebP copies and always serve the original (favicons,
  logos, images that must stay byte-for-byte). "Include and optimize" undoes it.
Both are also bulk actions. The site icon (favicon) is excluded automatically.

== WP-CLI ==

wp ehio status
wp ehio queue --all              # images uploaded before the plugin
wp ehio queue --all --force      # whole library (after a migration without uploads-optimized)
wp ehio queue 123 456            # re-optimize now (also lifts an exclusion)
wp ehio exclude 123 456          # serve the originals, delete the copies
wp ehio retry                    # failed -> pending
wp ehio stop                     # take waiting images out of the queue
wp ehio htaccess                 # rewrite delivery rules
wp ehio connect <token>          # store and verify an Access Token
wp ehio check                    # ask the worker for the current state
wp ehio disconnect               # remove the token from this site
wp ehio config --formats=avif,webp --quality-webp=80 --quality-avif=50

== Notes ==

* Apache and LiteSpeed (Hostinger) use the .htaccess rules. nginx-only hosts need the
  snippet shown on the admin page.
* CDNs: by default images are sent with "Cache-Control: private" (as Converter for
  Media does), so Cloudflare Free and similar CDNs pass them through and never cache
  one format for every browser. Browsers still cache them for 7 days. If the CDN keeps
  one copy per Accept header (Cloudflare Pro+ "Vary for Images", BunnyCDN), tick
  "My CDN keeps a separate copy per browser format" under Output.
* Page caches: the plugin marks its API answers as uncacheable (LiteSpeed Cache,
  WP Rocket, W3TC, Cache-Control for CDNs). If a cache still stores /wp-json/ehio/,
  exclude that path.
* Security plugins that block the REST API for anonymous requests must allow the
  ehio/v1 namespace.
* Add wp-content/uploads-optimized/ to .gitignore: it is generated and can be rebuilt.

== Updates ==

Updates come from GitHub Releases (https://github.com/Angkul/ehowme-image-optimizer).
WordPress shows them on Dashboard > Updates and Plugins; visiting Dashboard > Updates checks right away.

To release: raise the version in ehowme-image-optimizer.php (header and EHIO_VERSION) and
"Stable tag" here, add a changelog entry, commit, then push a tag with the same number:

    git tag v1.1.1 && git push origin main --tags

The GitHub Action builds ehowme-image-optimizer.zip and attaches it to the release.
It refuses to build when the tag and the version numbers in the files disagree.

== Changelog ==

= 1.1.1 =
* Full details window: description, installation, FAQ, screenshots and banner.
* The Plugins row shows "View details" and a link to the Thai manual.

= 1.1.0 =
* New setting "Small sizes": skip thumbnails under 200 or 400 px to keep fewer files on hosting plans with a file (inode) limit. Copies already made for those sizes are removed in the background.
* Removing heavier AVIF copies is lighter on big sites: it lists folders only, works folder by folder and carries on where it stopped, runs one at a time, and keeps within the host's PHP time limit.
* The settings page wakes the worker when images wait, and warns about a stuck queue after 45 minutes instead of 15 (the worker now checks idle sites every 30 minutes).
* `wp ehio config` no longer resets the other settings.

= 1.0.9 =
* An AVIF copy that is not smaller than the WebP copy is no longer kept: browsers that take AVIF get the lighter WebP instead.
* After the update, existing AVIF copies heavier than their WebP are removed in the background. To do it now: Advanced tab › "Remove heavier AVIF copies" (or `wp ehio prune-avif`).

= 1.0.8 =
* Shorter plugin description on the Plugins screen.

= 1.0.7 =
* Start bulk optimization converts only images that are not optimized yet; turn on "Convert optimized images again" to redo all.
* Folders are counted as soon as they are turned on (and after an import), so "Not optimized yet" is right before you press Start.
* Import from Converter for Media: images whose copies were larger than the original count as optimized (original kept) instead of being converted again.
* Stop button icon.

= 1.0.6 =
* Updates through GitHub Releases, like plugins from WordPress.org.

= 1.0.5 =
* Status counts in Bulk optimization open the Media Library filtered to that state; new state filter in the list view.
* Stop button for bulk optimization (wp ehio stop).
* Shows when the worker owner paused the site.
* Follows the worker to a new address (img.ehowme.com) after Check connection.

= 1.0.4 =
* Sends all copies of an image in one request, fewer PHP requests on shared hosting.
* Firewall and bot-protection guide in Advanced Settings.

= 1.0.3 =
* General and Advanced Settings tabs, plugin icon.

= 1.0.2 =
* Import from Converter for Media.

= 1.0.0 =
* First release.
