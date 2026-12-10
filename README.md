# Laravel Sail images

Prebuilt [Laravel Sail](https://laravel.com/docs/sail) runtime images, so a project does not have to build its
own image from `vendor/laravel/sail` — and can run `composer install` before `vendor/` exists.

The images are built from the runtimes of the latest Sail release, for `amd64` and `arm64`, every Monday and on
every push to `main`.

## Images

| PHP | Image                                |
|-----|--------------------------------------|
| 8.3 | `ghcr.io/maarheeze/laravel-sail:8.3` |
| 8.4 | `ghcr.io/maarheeze/laravel-sail:8.4` |
| 8.5 | `ghcr.io/maarheeze/laravel-sail:8.5` |
| 8.6 | `ghcr.io/maarheeze/laravel-sail:8.6` |

Each image is also tagged with the Sail version it was built from, e.g. `8.5-sail-v1.71.0`.

## Use it in a project

Replace the `build` block of the `laravel.test` service in `compose.yml` with the image:

```yaml
services:
    laravel.test:
        image: ghcr.io/maarheeze/laravel-sail:8.5
        environment:
            WWWUSER: '${WWWUSER:-1000}'
```

On a fresh checkout, install the Composer dependencies with:

```bash
docker compose run --rm --no-deps laravel.test composer install
```

After that, `vendor/bin/sail` works as usual.

## Add a PHP version

Add the version to both `php` lists in `.github/workflows/build.yml`. It must exist as a runtime in Sail's
`runtimes` folder.
