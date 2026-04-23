This page summarises the public classes in `phpgt/session`.

It is not a replacement for the source code, but it gives a quick map of what each class is for.

## Session

Namespace: `GT\Session\Session`

`Session` represents the whole PHP session.

Constructor:

```php
public function __construct(
	SessionHandlerInterface $sessionHandler,
	iterable $config = [],
	?string $id = null,
)
```

Common methods:

- `getStore(string $namespace, bool $createIfNotExists = false): ?SessionStoreInterface`
- `get(string $key): mixed`
- `set(string $key, mixed $value): void`
- `contains(string $key): bool`
- `remove(string $key): void`
- `getId(): string`
- `write(): bool`
- `kill(): void`

Typed getter methods come from `TypeSafeGetter`.

## SessionStore

Namespace: `GT\Session\SessionStore`

`SessionStore` represents one area of the session. It extends `ArrayIterator` and implements `SessionStoreInterface`.

Common methods:

- `get(string $key): mixed`
- `set(string $key, mixed $value): void`
- `contains(string $key): bool`
- `remove(?string $key = null): void`
- `getStore(string $namespace, bool $createIfNotExists = false): ?SessionStore`
- `createStore(string $namespace): SessionStore`
- `write(): void`

`set()` and `remove()` persist the root session data through the owning `Session`.

## SessionStoreInterface

Namespace: `GT\Session\SessionStoreInterface`

This is the interface to type-hint when a class only needs one session area.

```php
use GT\Session\SessionStoreInterface;

class Preferences {
	public function __construct(
		private SessionStoreInterface $session
	) {}
}
```

It extends:

- `SessionContainer`
- `Gt\TypeSafeGetter\TypeSafeGetter`
- `Countable`

## SessionContainer

Namespace: `GT\Session\SessionContainer`

Small interface for basic key/value access:

- `get(string $key): mixed`
- `set(string $key, mixed $value): void`
- `contains(string $key): bool`
- `remove(string $key): void`

## SessionArrayWrapper

Namespace: `GT\Session\SessionArrayWrapper`

`SessionArrayWrapper` adapts an array to the `SessionContainer` interface.

```php
use GT\Session\SessionArrayWrapper;

$data = [];
$container = new SessionArrayWrapper($data);
$container->set("name", "Cody");
```

The array is held by reference, so changes through the wrapper update the original array.

## SessionSetup

Namespace: `GT\Session\SessionSetup`

`SessionSetup` creates a handler class and registers it with PHP when needed.

```php
use GT\Session\FileHandler;
use GT\Session\SessionSetup;

$handler = (new SessionSetup())->attachHandler(FileHandler::class);
```

It returns a `SessionHandlerInterface`.

## Handler

Namespace: `GT\Session\Handler`

Abstract base class for handlers. It implements `SessionHandlerInterface` and declares the standard session handler methods.

Most applications use `FileHandler`, `RedisHandler`, PHP's built-in `SessionHandler`, or a custom handler.

## FileHandler

Namespace: `GT\Session\FileHandler`

Stores session data as files under `<save-path>/<session-name>/`.

Public methods are the standard `SessionHandlerInterface` methods:

- `open()`
- `close()`
- `read()`
- `write()`
- `destroy()`
- `gc()`

## RedisHandler

Namespace: `GT\Session\RedisHandler`

Stores session data in Redis-compatible storage. The handler expects a Redis DSN as `save_path`.

See [[Redis session storage]] for DSN examples and query parameters.

## Flash

Namespace: `GT\Session\Flash`

Small helper for queued one-request messages.

Methods:

- `put(string $name, string $message): void`
- `consume(string $name): ?FlashMessage`

## FlashMessage

Namespace: `GT\Session\FlashMessage`

Read-only value object returned by `Flash::consume()`.

Properties:

- `name`
- `message`

## Backwards-compatible namespace prefix

New documentation and examples use `GT\Session`.

Composer still maps `Gt\Session` to the same source directory for older code. That compatibility mapping is there to avoid breaking projects during upgrade, not as the preferred namespace for new examples.
