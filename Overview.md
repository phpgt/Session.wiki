PHP sessions let a server recognise the same visitor across multiple HTTP requests.

HTTP itself is stateless. When someone loads one page, then clicks to another page, the second request does not automatically know anything about the first one. PHP solves this by sending a session cookie to the browser. The cookie contains a session ID, and PHP uses that ID to find the matching data on the server.

The important part is that the cookie only identifies the session. The actual session data should stay on the server.

## Why wrap PHP sessions in objects?

Native PHP exposes session values through `$_SESSION`. That works, but it means any line of PHP can read or change any session value.

This library gives us a smaller, safer shape:

- `Session` represents the whole session.
- `SessionStore` represents one named area inside the session.
- Dot-notation keys let us write simple code while keeping data grouped.
- Type-safe getters make common reads clearer.

## The basic pattern

```php
use GT\Session\Session;

function do_login(Session $session, User $user):void {
	$session->set("auth.userId", $user->id);
	$session->set("auth.email", $user->email);
}

function go(Session $session):void {
	$email = $session->getString("auth.email");

	if($email) {
		echo "Welcome back, $email";
	}
}
```

The full key is written as a string, but the library stores the data in nested `SessionStore` objects. The `auth` store contains `userId` and `email`.

## Encapsulation

The most useful part of this library is that we can pass a smaller store to another object:

```php
use GT\Session\Session;
use GT\Session\SessionStoreInterface;

class LoginTracker {
	public function __construct(
		private SessionStoreInterface $session
	) {}

	public function markAttempt():void {
		$count = $this->session->getInt("attempts") ?? 0;
		$this->session->set("attempts", $count + 1);
	}
}

function example(Session $session):void {
	$tracker = new LoginTracker(
		$session->getStore("auth", true)
	);

	$tracker->markAttempt();
}
```

`LoginTracker` can read and write inside `auth`, but it has no direct access to other top-level stores.

> [!NOTE]
> WebEngine's protected global behaviour is designed around this idea. Application code should ask for the objects it needs instead of reaching into PHP superglobals.

---

Next, build the smallest standalone example in the [[Quick start guide]].
