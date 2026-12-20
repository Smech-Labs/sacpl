# Packaging SACPL

**SPDX identifier:** `LicenseRef-SACPL`
**License name:** Smech's AI Coder's Public License
**Text:** `LICENSES/LicenseRef-SACPL.txt` (same as `LICENSE.txt`)

SACPL is not on the SPDX License List, so the identifier uses the
`LicenseRef-` form that the SPDX specification reserves for custom licenses.

## Always paired

SACPL must be paired with another license (Section 9). The SPDX expression
joins them with `AND`, so both apply at once:

    LicenseRef-SACPL AND MIT

The paired license can be any other license (MIT, BSD-3-Clause, Apache-2.0,
GPL-2.0-or-later, ...). A package that names only SACPL is not offered under it.

## What the license requires of users

Keep the license text and notices, and credit the licensor by name in every
product or derivative that contains any part of the Work. No copyleft.

## Fedora / RPM

    License:        LicenseRef-SACPL AND MIT
    %license LICENSE.txt LICENSES/MIT.txt

Fedora Legal has not reviewed SACPL, so it is not on the allowed list. Expect
a review request when you submit a package.

## Debian

In `debian/copyright` (machine-readable format):

    Files: *
    Copyright: 2026 Smech <smech@smech.xyz>
    License: SACPL and Expat

    License: SACPL
     <full text of LICENSE.txt, each line indented by one space>

    License: Expat
     <full text of LICENSES/MIT.txt, each line indented by one space>

Debian has not reviewed SACPL against the DFSG.

## Other

Arch: `license=('custom:SACPL' 'MIT')`, install the texts to
`/usr/share/licenses/$pkgname/`.
Alpine: `license="custom:SACPL MIT"`, install the texts under
`/usr/share/licenses/`.
