# AI URL Detector for Laravel

[![Latest Version on Packagist](https://img.shields.io/packagist/v/sharpapi/laravel-content-detect-urls.svg?style=flat-square)](https://packagist.org/packages/sharpapi/laravel-content-detect-urls)
[![Total Downloads](https://img.shields.io/packagist/dt/sharpapi/laravel-content-detect-urls.svg?style=flat-square)](https://packagist.org/packages/sharpapi/laravel-content-detect-urls)

> **Deprecated:** the SharpAPI endpoint behind this package stops working on **2027-06-16**. Until then `detectUrls()` keeps working and raises an `E_USER_DEPRECATED` notice. Plan a replacement before that date.

This package provides a Laravel integration for the SharpAPI URL Detection service. It allows you to automatically detect and extract URLs from text content, which is perfect for content moderation, data extraction, and link validation.

## Installation

You can install the package via composer:

```bash
composer require sharpapi/laravel-content-detect-urls
```

## Configuration

Publish the config file with:

```bash
php artisan vendor:publish --tag="sharpapi-content-detect-urls"
```

This is the contents of the published config file:

```php
return [
    'api_key' => env('SHARP_API_KEY'),
    'base_url' => env('SHARP_API_BASE_URL', 'https://sharpapi.com/api/v1'),
    'api_job_status_polling_wait' => env('SHARP_API_JOB_STATUS_POLLING_WAIT', 180),
    'api_job_status_polling_interval' => env('SHARP_API_JOB_STATUS_POLLING_INTERVAL', 10),
    'api_job_status_use_polling_interval' => env('SHARP_API_JOB_STATUS_USE_POLLING_INTERVAL', false),
];
```

Make sure to set your SharpAPI key in your .env file:

```
SHARP_API_KEY=your-api-key
```

## Usage

```php
use SharpAPI\ContentDetectUrls\ContentDetectUrlsService;

$service = new ContentDetectUrlsService();

// Detect URLs in text
$detectedUrls = $service->detectUrls(
    'Check out these websites: example.com, https://github.com, and www.laravel.com/docs'
);

// detectUrls() returns a status URL; fetchResults() polls until the job is done
$job = $service->fetchResults($detectedUrls);
$urls = json_decode($job->getResultJson(), true); // list of ['url' => ..., 'protocol' => ...]
```

## Parameters

- `text` (string): The text content to analyze for URLs

## Response Format

The response is a JSON string containing an array of detected URLs with their protocols:

```json
[
  {
    "url": "http://example.com",
    "protocol": "http"
  },
  {
    "url": "https://github.com",
    "protocol": "https"
  },
  {
    "url": "http://www.laravel.com/docs",
    "protocol": "http"
  }
]
```

## Features

- Automatically detects URLs in text content
- Works with various URL formats (with or without protocol, with or without www)
- Identifies the protocol for each URL
- Handles URLs with different TLDs (.com, .org, .io, etc.)
- Useful for content moderation, data extraction, and link validation

## AI agents (Laravel Boost)

This package ships a [Laravel Boost](https://github.com/laravel/boost) skill, `sharpapi-content-detect-urls`. It teaches AI coding agents the async submit-then-`fetchResults()` flow, the queued-job recipe, the result shape and the testing approach. Boost 2 or newer is required. In your app:

```bash
composer require laravel/boost --dev
php artisan boost:install          # first time
php artisan boost:update --discover # already using Boost
```

Select `sharpapi/laravel-content-detect-urls` when Boost lists the packages it found. The skill loads on demand; no always-on guideline is added.

## Links

The endpoint behind this package is retired on 2027-06-16. Learn more about [SharpAPI Content & Marketing Automation APIs](https://sharpapi.com/en/catalog/ai/content-marketing-automation) on SharpAPI.com.

Related APIs on SharpAPI.com:

- [Address Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/address-detector)
- [Spam Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/spam-detector)
- [AI Content Detector API](https://sharpapi.com/en/catalog/ai/content-marketing-automation/ai-content-detector)

SharpAPI is a product of [A2Z WEB PTE. LTD.](https://a2zweb.co/).

## Credits

- [Dawid Makowski](https://github.com/dawidmakowski)
- [All Contributors](../../contributors)

## License

The MIT License (MIT). Please see [License File](LICENSE.md) for more information.