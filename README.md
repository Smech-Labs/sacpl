# SACPL: Smech's AI Coder's Public License v0.1

An experimental permissive license for projects where AI tools wrote part of
the code ("vibe-coded" projects). It is meant to remove the ambiguity about
whether AI-generated parts are covered.

## The idea in five lines

1. A human directed the AI, so the whole project is the licensor's Work.
2. One license covers every part of the Work, AI-written or not.
3. The permissions and conditions apply to every part whether or not copyright
   exists in it. Where it does not, SACPL works as an agreement you accept by
   using the Work. Nothing is dedicated to the public domain.
4. The conditions: keep the notices and credit the licensor by name (even for
   AI-generated or public-domain-looking parts), and disclose AI use in
   contributions.
5. SACPL must be paired with another license (Section 9), joined with AND, so
   both apply. Example: `LicenseRef-SACPL AND MIT`.

## What it does and does not do

- It gives users clear permission in every case. That is the ambiguity it fixes.
- It is permissive, so it combines with GPL-family and BSD-family code.
- It binds people who accept it (by using the Work), including for parts with
  no copyright. It cannot bind a stranger who copies one unmodified generated
  file and never accepts it, and it cannot create copyright where the law
  finds none.
- It has no training ban and no field-of-use limits, so it stays compatible.

## Using it

Put the text in `LICENSES/LicenseRef-SACPL.txt` and the paired license's text
next to it (for example `LICENSES/MIT.txt`). Mark each file with the paired
expression, for example `LicenseRef-SACPL AND MIT`, and see PACKAGING.md.

Keep a `PROVENANCE` file and commit trailers (`Assisted-by: ...`) so Section 2
is backed by records.

## Status

Written by Smech with Claude Sonnet 5.5 (AI-assisted). Not reviewed by a lawyer.
Distros (Fedora, Debian) treat it as an unknown license until reviewed.
