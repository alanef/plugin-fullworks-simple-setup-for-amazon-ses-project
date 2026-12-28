# Surface checks: 1.5.1

No surface runner in this repo; sweep by a local gate script, not in the repo (anonymous home and login, admin dashboard, plugins.php and every plugin admin page in the menu; fails on HTTP != 200, PHP fatal/warning/notice/deprecated in the page, or any debug.log line). WordPress 7.2.


## PHP 8.4.28 at 1595045

- ok 200 anon home
- ok 200 anon login page
- ok 200 admin dashboard
- ok 200 admin plugins.php
- ok 200 admin options-general.php?page=fullworks-simple-setup-for-amazon-ses
- debug.log lines: 0

## PHP 8.2.37 at 1595045

- ok 200 anon home
- ok 200 anon login page
- ok 200 admin dashboard
- ok 200 admin plugins.php
- ok 200 admin options-general.php?page=fullworks-simple-setup-for-amazon-ses
- debug.log lines: 0
- MARK84: exit 0
- TESTLOW: exit 0
- SURF84: exit 0
- SURFLOW: exit 0

Low PHP is 8.2, the plugin's Requires PHP (8.2), not 7.4. The bundled AWS SDK is resolved per PHP version (composer.lock is not committed). CI builds on the Requires PHP version, so the zip carries a platform check of PHP 8.2; the released 1.5.0 zip does the same. The 8.2 run used vendor resolved for 8.2, as the zip will.
