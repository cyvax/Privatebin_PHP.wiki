# Advanced

All clients accept custom HTTP and encryption implementations via constructor injection.

Typical use cases include:

- replacing cURL with Guzzle or Symfony HTTP Client
- adding custom logging or retry logic
- integrating alternate encryption implementations
- testing with mocked transports

Both interfaces are considered stable extension points and are safe to implement in userland code.

---

## Custom HTTP client

Implement `Cyvax\Contracts\HttpClientInterface` to replace the default cURL transport.

```php
namespace Cyvax\Contracts;

interface HttpClientInterface
{
    public function request(
        string $url,
        string $method,
        array $headers,
        bool $sslVerify,
        string $body = ""
    ): string;
}
```

`request()` must return the raw response body as a string and throw `Cyvax\Exceptions\PrivatebinException` on failure.

```php
use Cyvax\Contracts\HttpClientInterface;
use Cyvax\Exceptions\PrivatebinException;

class MyHttpClient implements HttpClientInterface
{
    public function request(string $url, string $method, array $headers, bool $sslVerify, string $body = ""): string
    {
        // return raw response body as string
        // throw PrivatebinException on failure
    }
}
```

Inject it:

```php
use Cyvax\Clients\Privatebin;

// Custom HTTP client
$client = new Privatebin([], new MyHttpClient());
```

---

## Custom encryptor

Implement `Cyvax\Contracts\PasteEncryptorInterface` to replace the default AES-256-GCM encryption.

```php
namespace Cyvax\Contracts;

interface PasteEncryptorInterface
{
    public function encrypt(
        array $pasteData,
        string $compression,
        string $formatter,
        bool $discussion,
        bool $burn,
        string $expire,
        ?string $userPassword = null,
        bool $debug = false
    ): array; // array{data: array, b58: string}

    public function decrypt(
        array $fetchResult,
        string $b58,
        ?string $userPassword = null
    ): array; // array{paste: string, attachment: string|null, attachment_name: string|null}
}
```

Inject it:

```php
use Cyvax\Clients\Privatebin;

// Custom encryptor
$client = new Privatebin([], null, new MyEncryptor());
```
