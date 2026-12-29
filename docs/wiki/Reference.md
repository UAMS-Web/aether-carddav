What the add-on provides in release v0.1.0.

| Area | Provided |
| --- | --- |
| Settings | None. `config/aether-carddav.php` returns an empty array. |
| Control Panel screens, fieldtypes, widgets | None |
| Permissions | None |
| Tags, modifiers, scopes | None |
| Commands | None |
| Routes | None |

Publishing the configuration only places the empty file in the host's `config/` directory:

```bash
php artisan vendor:publish --tag=aether-carddav-config
```

Nothing reads the file yet, so a key added to it has no effect.

## Requirements

PHP 8.4 or later and Statamic 6.43.2 or later.
