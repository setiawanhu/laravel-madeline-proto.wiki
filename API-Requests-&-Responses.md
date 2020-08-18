## Requests

For convenience, we may pass a [TelegramObject](https://github.com/setiawanhu/laravel-madeline-proto/blob/master/src/TelegramObject.php) to the first argument of all the wrapped methods which contains the target method payload. It's fields will be sent as payload.

example:

```php
$payload = new TelegramObject();
$payload->peer = '@your_username';
$payload->message = 'Your Message';

Messages::sendMessage($payload);
```

The [TelegramObject](https://github.com/setiawanhu/laravel-madeline-proto/blob/master/src/TelegramObject.php)'s constructor also accepting array arguments:

```php
$payload = new TelegramObject([
    'peer' = '@your_username',
    'message' = 'Your Message'
]);

Messages::sendMessage($payload);
```

## Responses

All wrapped methods return a [TelegramObject](https://github.com/setiawanhu/laravel-madeline-proto/blob/master/src/TelegramObject.php) instance which wrapping the array response from Telegram api into an "object notated" response. The [TelegramObject](https://github.com/setiawanhu/laravel-madeline-proto/blob/master/src/TelegramObject.php) implements the `Illuminate\Contracts\Support\Arrayable` contract.

examples:

```php
$response = Messages::sendMessage('@your_username', 'Your Message');

dd($response->toArray());
```

## Wrapped apis

- [Messages](https://github.com/setiawanhu/laravel-madeline-proto/blob/master/src/ClientMessages.php) (WIP)