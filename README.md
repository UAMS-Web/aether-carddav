# Aether CardDav

A Statamic add-on for the live-synced contacts question: whether people-directory entries can be offered as a CardDAV address book that Google Contacts, iCloud and Outlook subscribe to, so a saved contact stays current as the entry changes. It starts as research (`UAMS-Web/aether-carddav#1`); the add-on holds the code only if that research decides the idea is worth building.

## Requirements

- PHP 8.4 or later
- Statamic 6.43.2 or later

## Installation

```bash
composer require uams-web/aether-carddav
```

Statamic discovers the service provider through `extra.laravel.providers` in `composer.json`, so there is nothing to register by hand. To change the add-on's settings, publish its configuration to the host's `config/` directory:

```bash
php artisan vendor:publish --tag=aether-carddav-config
```

## Development

- [Development guide](docs/DEVELOPMENT.md): the host application the add-on is exercised in, and the commands to run.
- [Submission checklist](docs/SUBMISSION.md): the Packagist and Marketplace steps.
- `composer ci` runs the gate: repository guards, Pint, Rector, Larastan and Pest.
