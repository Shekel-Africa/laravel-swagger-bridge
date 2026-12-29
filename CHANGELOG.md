# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.0] - 2026-12-29

### Changed
- Supports Laravel 9, 10, 11, 12 and 13 (`laravel/framework: ^9.0|^10.0|^11.0|^12.0|^13.0`). No source change was needed: the suite (36 tests) passes unchanged on Laravel 9.52/PHP 8.1, 10.50/PHP 8.1, 11.57/PHP 8.2, 12.78/PHP 8.4 and 13.49/PHP 8.4.
- Released as a major version so projects pinned to `^1.0` keep Laravel 9 behaviour and dependency resolution; v1.x stays on Laravel 9.
- Development dependencies widened to match: `orchestra/testbench ^7.0` to `^11.0`, `phpunit/phpunit ^9.5` to `^12.0`; the `symfony/* 6.0.*` pins are removed.
- `phpunit.xml` no longer forces a coverage report on every run. PHPUnit 10+ runs no tests when coverage is configured without a driver; use `--coverage-text` when you want coverage.
- `composer.lock` is no longer committed. It is a library: consumers never use it, and the old lock pinned Laravel 9.

## [1.1.0] - 2026-03-05

### Added
- `QueryRequest` abstract base class (`Shekel\SwaggerBridge\Http\Requests\QueryRequest`) for GET request query-parameter validation and automatic OpenAPI query-parameter schema generation.
- `make:query-request` Artisan command for scaffolding new `QueryRequest` subclasses (e.g. `php artisan make:query-request Users/ListUsersRequest`).
- PHPDoc-based schema extraction in `ResourceMapper`: the `@return` annotation on `toArray()` is now parsed using `phpstan/phpdoc-parser`, supporting generics (`array<string, mixed>`), array shapes (`array{id: int, name: string}`), nullable types, and union types.
- Added `phpstan/phpdoc-parser` (^2.3) as a required dependency to enable PHPDoc type parsing.

## [1.0.0] - 2026-02-17

### Added
- Initial release of Laravel Swagger Bridge.
- `RequestMapper` for mapping Laravel Form Requests to OpenAPI Request Bodies and Query Parameters.
- `ResponseMapper` for mapping Laravel JsonResources and Collections to OpenAPI Responses.
- `ResourceMapper` for extracting schemas from Laravel JsonResources.
- `LaravelProcessor` for automatic route detection and OpenAPI documentation generation.
- `SwaggerBridgeServiceProvider` for Laravel integration.

### Fixed
- Fixed `ResponseMapperTest` failures by correctly passing the `Analysis` object to the `map` method.
- Updated `ResponseMapper` to ensure a generic 200 response is added when no specific type hints are found.
