# Engineering Examples: Good vs. Bad

[Home](../../README.md) · [Official References](references.md)

These examples show small pieces of code, not a complete plugin. The bad examples show what to avoid. The good examples solve one problem at a time. Follow the other checks in the guide when building a real plugin. Names starting with `wpdf_example_` are sample names. Use your own unique prefix.

## 1. Load assets only when needed (PF-01, WP-06)

**Bad:** Load a feature's script on every page, even when the feature is not shown.

```php
add_action( 'wp_enqueue_scripts', function () {
	wp_enqueue_script( 'wpdf-example', plugins_url( 'assets/app.js', __FILE__ ) );
} );
```

**Good:** In the main plugin file, load the script only for the page type using the feature.

```php
function wpdf_example_enqueue_assets() {
	if ( ! is_singular( 'product' ) ) {
		return;
	}

	wp_enqueue_script(
		'wpdf-example',
		plugins_url( 'assets/app.js', __FILE__ ),
		array(),
		'1.0.0',
		array( 'in_footer' => true )
	);
}
add_action( 'wp_enqueue_scripts', 'wpdf_example_enqueue_assets' );
```

This example assumes a product post type and a script used on single-product pages. A shortcode or block may need to load its script when it renders. Use the real script dependencies and the version of the file you ship.

**Check:** Open a page that uses the feature and one that does not. Confirm the script loads only on the first.

[WordPress script API](https://developer.wordpress.org/reference/functions/wp_enqueue_script/)

## 2. Limit database work (PF-02)

**Bad:** Fetch every matching post to display only a few recent items.

```php
$posts = get_posts(
	array(
		'post_type'      => 'post',
		'posts_per_page' => -1,
	)
);
```

**Good:** Request only the records the interface needs.

```php
$posts = get_posts(
	array(
		'post_type'      => 'post',
		'post_status'    => 'publish',
		'posts_per_page' => 10,
		'orderby'        => 'date',
		'order'          => 'DESC',
	)
);
```

**Check:** Test with a large content collection. Confirm the query has a limit and displays the right records.

## 3. Make controls accessible (AX-01, AX-02)

**Bad:** Use a clickable element without keyboard support or a name that tells users what it does.

```html
<div onclick="saveSettings()">💾</div>
```

**Good:** Use a native submit button inside the form.

```html
<button type="submit">Save settings</button>
```

The form still needs the right action, server-side input checks, access checks, and accessible status messages. Make text translatable if the plugin generates it.

**Check:** Use Tab and Enter to reach and activate the control. Confirm it has an accessible name and visible focus.

[WordPress accessibility standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/accessibility/)

## 4. Escape text when displaying it (SE-02)

**Bad:** Echo a saved setting directly into HTML.

```php
echo get_option( 'wpdf_example_label', '' );
```

**Good:** Treat the saved setting as text and escape it when it is displayed.

```php
echo esc_html( (string) get_option( 'wpdf_example_label', '' ) );
```

This example is for HTML text. Attributes and URLs need their own escaping functions. Validate and sanitize input when saving the option.

**Check:** Enter text containing angle brackets. It should appear as text, not run as markup.

[WordPress security handbook](https://developer.wordpress.org/plugins/security/)

## 5. Require permissions for protected REST operations (SE-03, SE-06)

**Bad:** Make a private settings route public by returning true from its permission check.

**Good:** Register a protected route on the REST initialization hook and check the required capability.

```php
function wpdf_example_register_routes() {
	register_rest_route(
		'wpdf-example/v1',
		'/settings',
		array(
			'methods'             => WP_REST_Server::READABLE,
			'callback'            => 'wpdf_example_read_settings',
			'permission_callback' => function () {
				return current_user_can( 'manage_options' );
			},
		)
	);
}
add_action( 'rest_api_init', 'wpdf_example_register_routes' );

function wpdf_example_read_settings() {
	return rest_ensure_response(
		array(
			'label' => (string) get_option( 'wpdf_example_label', '' ),
		)
	);
}
```

This route reads a non-secret setting. Use a more limited permission if the action does not need access to site-wide settings. Choose the right REST sign-in method for the caller. When reading a specific record, check permission to access that record.

**Check:** Test as an authorized administrator, a low-privilege user, and a logged-out visitor. Only the authorized administrator should receive the data.

[REST route registration](https://developer.wordpress.org/reference/functions/register_rest_route/) · [REST authentication](https://developer.wordpress.org/rest-api/using-the-rest-api/authentication/)

## 6. Keep dates accurate (DL-04)

**Bad:** Pass a timestamp already adjusted for the site timezone to a function that expects a true Unix timestamp.

```php
echo esc_html( wp_date( 'Y-m-d H:i', current_time( 'timestamp' ) ) );
```

**Good:** Use a true timestamp for a moment in time, then apply the site timezone at display.

```php
$timestamp = time();
echo esc_html( wp_date( 'Y-m-d H:i', $timestamp ) );
```

Date-only values, such as a birthday, need to stay dates. Local appointment times may need the original timezone. Do not change PHP’s global timezone.

**Check:** Test in a site timezone that is not UTC and across daylight-saving transitions where relevant.

[WordPress current time](https://developer.wordpress.org/reference/functions/current_time/) · [WordPress date display](https://developer.wordpress.org/reference/functions/wp_date/)

## 7. Preserve data on deactivation (DL-06, DL-07)

**Bad:** Delete saved settings and user records whenever the administrator disables a plugin.

**Good:** Stop the plugin’s scheduled tasks when it is turned off. Keep saved settings. Describe how uninstalling may permanently remove data and require the right permission.

```php
function wpdf_example_deactivate() {
	wp_clear_scheduled_hook( 'wpdf_example_refresh' );
}
register_deactivation_hook( __FILE__, 'wpdf_example_deactivate' );
```

This example belongs in the main plugin file and assumes the scheduled event has no arguments. If scheduled jobs have arguments or the plugin supports Multisite, clear the matching jobs for that design.

**Check:** Deactivate and reactivate. Confirm data is preserved and recurring jobs are not duplicated.

## 8. Avoid duplicate search metadata (DS-02)

**Bad:** Print a canonical URL, page title, and structured data on every page without checking what WordPress and the active SEO plugin already provide.

**Good:** Find which tool already sets each page detail. Use documented hooks or APIs only on pages that need them. Leave other pages alone.

**Check:** Check the page HTML. Confirm one correct canonical URL and accurate page details. Test typical public and private pages.

[Google Search Essentials](https://developers.google.com/search/docs/essentials)

## 9. Handle automated abuse without harming users (SE-09)

**Bad:** Block all unfamiliar traffic or trust a browser user-agent string as proof of identity.

**Good:** Limit how often costly public actions can run. Check input, limit work, and require permission for protected actions. Use login safeguards at the site level instead of building a login security system into every plugin.

**Check:** Check that real users, assistive tools, and allowed search crawlers can still do their tasks. Confirm the site handles too many requests safely.

[WordPress brute-force guidance](https://developer.wordpress.org/advanced-administration/security/brute-force/)

## 10. Measure the whole workflow (PF-07, VR-04)

**Bad:** Test a simple blank page, obtain a high Lighthouse score, and claim every feature is fast and accessible.

**Good:** Measure actual pages containing the feature on mobile and desktop. Test interactions, keyboard navigation, and errors. Review real-user data where available. Note changes from the starting measurement.

**Check:** Save the tested URL, configuration, device, result, and known limitations. Test scores do not prove WCAG conformance or guarantee search rankings. Test before release on a representative site. Plan live checks under VR-10.

[Web Vitals](https://web.dev/articles/vitals) · [PageSpeed Insights](https://developers.google.com/speed/docs/insights/v5/about)

## 11. Prevent double processing (FU-03, SE-10, TR-04)

**Bad:** Record a purchase as paid based only on a browser return URL, or process the same payment notification twice.

**Good:** Verify the notification using the payment provider's documented method. Match the transaction, amount, and currency to the expected order. Record the provider’s event ID. Use a database uniqueness rule or a transaction to make sure the important change happens only once, even if requests arrive at the same time.

**Check:** Send the same test notice twice and confirm only one state change. Reject invalid notices or notices that do not match the order. Check recovery after an interrupted action.

## 12. Review AI-generated code (SE-13, VR-03)

**Bad:** Publish a generated feature because it looks polished or a scanner found no problems.

**Good:** Review the actual WordPress APIs, permissions, dependency licenses, error handling, and intended behavior. Test actions that should succeed and actions that should fail. Keep evidence of what passed.

**Check:** Identify what the change should do, what it must reject, and which existing feature could break. Verify each.
