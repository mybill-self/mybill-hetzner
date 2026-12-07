# Hetzner integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `hetzner`
- Class: `Modules\Providers\Hetzner\HetznerProvider`
- Installed path: `modules/providers/hetzner/HetznerProvider.php`

## Settings

- `cloud_token` (password) — Cloud API Token. Cloud Console → project → Security → API tokens (Read & Write). One token per project.
- `robot_user` (text) — Robot Webservice User. Robot → Settings → Webservice and app settings. Needed for dedicated servers.
- `robot_password` (password) — Robot Webservice Password

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
