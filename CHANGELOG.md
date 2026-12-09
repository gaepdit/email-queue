# Changelog

## [2026.12.9] - 2026-12-09

- Upgraded to .NET 11.

## [2026.10.30] - 2026-10-30

- Added SQL Server as an optional database provider.

## [2026.10.20] - 2026-10-20

- Updated dependencies.

## [2026.7.22] - 2026-07-22

- Updated NuGet packages.

## [2026.7.21] - 2026-07-21

- Updated NuGet packages.

## [2026.5.4] - 2026-05-04

- Email recipients (and CC recipients) can now be formatted with display names. For example,
  `"User Name <user.name@example.com>"`.

## [2026.4.24] - 2026-04-24

- Added a DB connection check to the `/health` endpoint and added a response at the root `/` endpoint.

## [2026.4.16] - 2026-04-16

- Updated NuGet packages.

## [2026.1.15] - 2026-01-15

- Skipped emails are included in the `/batch-failures` endpoint.
- Updated to .NET 10.

## [2025.11.19] - 2025-11-19

- Added a new endpoint, `/batch-failures`, to return details on only the failed items from a batch.

## [2025.11.18] - 2025-11-18

- Recipients (including CC recipients) are trimmed and filtered for duplicates.

## [2025.8.7] - 2025-06-25

- Added three new API endpoints: `/version`, `/check-api`, and `/add-to-batch`. See the Readme file for details.

## [2025.6.25] - 2025-06-25

- Added a field to save the reason for email failures.

## [2025.6.12] - 2025-06-12

First production version.

[2025.6.12]: https://github.com/gaepdit/email-queue/releases/tag/v2025.6.12
[2025.6.25]: https://github.com/gaepdit/email-queue/releases/tag/v2025.6.25
[2025.8.7]: https://github.com/gaepdit/email-queue/releases/tag/v2025.8.7
[2025.11.18]: https://github.com/gaepdit/email-queue/releases/tag/v2025.11.18
[2025.11.19]: https://github.com/gaepdit/email-queue/releases/tag/v2025.11.19
[2026.1.15]: https://github.com/gaepdit/email-queue/releases/tag/v2026.1.15
[2026.4.16]: https://github.com/gaepdit/email-queue/releases/tag/v2026.4.16
[2026.4.24]: https://github.com/gaepdit/email-queue/releases/tag/v2026.4.24
[2026.5.4]: https://github.com/gaepdit/email-queue/releases/tag/v2026.5.4
[2026.7.21]: https://github.com/gaepdit/email-queue/releases/tag/v2026.7.21
[2026.7.22]: https://github.com/gaepdit/email-queue/releases/tag/v2026.7.22
[2026.10.20]: https://github.com/gaepdit/email-queue/releases/tag/v2026.10.20
[2026.10.30]: https://github.com/gaepdit/email-queue/releases/tag/v2026.10.30
[2026.12.9]: https://github.com/gaepdit/email-queue/releases/tag/v2026.12.9
