# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

`three_oh_eight/seo`: a thin add-on for `laravel/head`. Head renders the page head and owns the cascade; this package only adds what head lacks.

## Package Details

- **Namespace**: `ThreeOhEight\Seo`
- **Requires**: PHP 8.5+, `illuminate/*` ^13.17, `laravel/head` ~0.4.0
- **Auto-discovered**: `SeoServiceProvider` via composer.json `extra.laravel` (head's own provider is auto-discovered too)
- **Rule**: build only on head's public extension points (`TagRegistry::extend` / `Head::extend`, `Schema::register`, `Head` macros, container bindings). Never copy head's code.

## Architecture

Head resolves every page as defaults, then route `withHead()` metadata, then runtime `Head::` calls. `SeoServiceProvider` wires in:

1. **Config defaults**: `config/seo.php` is pushed into `Head::defaults()` on the head manager's first resolve (`callAfterResolving(HeadManager)`). The configured fallback title is pre-composed with the suffix because head renders a default title exactly.
2. **Head macros**: `Head::from(Seoable)` and `Head::canonicalWithout(array)` (uses `CanonicalUrl::without()` and `seo.canonical_strip`).
3. **Schema types** (`src/Schema`): `SoftwareApplication` (extends head's builder and replaces it on the factory, adding nullable setters, `price()`, `review()` and `softwareVersion()`), `WebApplication` (subclass of ours, so not an instance of head's `WebApplication`), `QaPage` (`#[SchemaType('QAPage')]`), `Question`, `Answer`, registered with `Schema::register()` so they resolve as `Schema::softwareApplication()` etc. Setters skip null and empty input via `Schema\Concerns\SetsFilledValues`, because head's validator throws on empty values outside production. `Question::toArray()` derives `answerCount`.
4. **`Seoable` / `HasSeo`**: models describe themselves with `toSeo(HeadManager $head)`.
5. **`WithSeo`**: Livewire `renderingWithSeo()` hook; calls the component's `seo(HeadManager)` or applies every public Seoable property.
6. **MCP server card**: opt-in `/.well-known/mcp*` routes served by `Http\ServerCardController` from `seo.server_card.card`.

## Key Design Decisions

- **Octane**: head keeps per-request state in a scoped binding; everything here is registered once per app.
- **Head's own builders cover** Article, BlogPosting, Event, Product, Offer, AggregateRating, Brand, BreadcrumbList, FAQPage, ItemList, ImageObject, Organization, Person, Place, ProfilePage, SoftwareApplication, WebApplication, WebPage, WebSite. Add a schema type here only when Google supports the rich result and an app needs it.
- **`og:url`** belongs to head since 0.6 (it falls back to the canonical); `tests/Feature/OgUrlTest.php` only guards that behaviour.
- **FAQPage** was dropped in 0.5: Google retired the rich result in May 2026.
- **Tests**: Testbench + Pest 5 with real head classes, no mocks. `tests/TestCase.php` has `headRoute()` and `withSeoConfig()`; `tests/Pest.php` has `jsonLdBlocks()`.

## Usage in Consuming Apps

```php
Route::get('/pricing', PricingController::class)->withHead(title: 'Pricing');

Head::from($post);
Head::schema(Schema::softwareApplication()->name('App')->price(0, 'EUR'));

// layout
@head
```

## Config

Publish with `php artisan vendor:publish --tag=seo-config`. Keys: `site_name`, `separator`, `title`, `description`, `auto_canonical`, `robots`, `og_type`, `og_image`, `twitter_card`, `twitter_image`, `twitter_site`, `canonical_strip`, `server_card`.
