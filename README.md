# Hetzner for MyBill

Hetzner Cloud servers through the Cloud API and dedicated servers through the Robot webservice.

This is the official Hetzner infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Hetzner website: https://www.hetzner.com

## Server types

Hetzner supports VPS and dedicated servers through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Hetzner** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Hetzner credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Cloud API Token | password | No |
| Robot Webservice User | text | No |
| Robot Webservice Password | password | No |

- **Cloud API Token** — Cloud Console → project → Security → API tokens (Read & Write). One token per project.
- **Robot Webservice User** — Robot → Settings → Webservice and app settings. Needed for dedicated servers.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-hetzner/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
