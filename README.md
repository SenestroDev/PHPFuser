# PHPFuser

A PHP 8 utility library that brings common web development tasks together in one package: routing, security, files, media, images, QR codes, mail, databases, FTP and more.

[![Packagist](https://img.shields.io/packagist/v/senestro/phpfuser)](https://packagist.org/packages/senestro/phpfuser)
[![PHP](https://img.shields.io/badge/PHP-%3E%3D8.0-777BB4)](https://www.php.net/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Features

| Area | Classes | What it does |
|---|---|---|
| Routing | `Route` | Laravel-style routes, groups, middleware and resources on top of bramus/router |
| HTTP | `Request`, `Http` | GET, POST, HEAD and upload requests |
| Security | `Aes`, `Csrf`, `CsrfSession`, `Captcha` | Encryption, CSRF tokens, image captchas |
| Authentication | `Instance\MultiAuth`, `Instance\Recaptcha`, `Instance\Session` | Time-based 2FA codes, reCAPTCHA verification, sessions and cookies |
| Files | `File`, `Path`, `Archive` | File and directory operations, path helpers, ZIP/TAR/GZ archives |
| Media | `Image`, `Audio`, `Video`, `Media` | Image editing and watermarking, durations, audio tags, type validation |
| QR codes | `QrCode`, `Instance\QrCode` | Generate (with logo or label) and read QR codes |
| Databases | `Instance\Database`, `Instance\DatabaseFile` | MySQLi wrapper and file-based database |
| Messaging | `Instance\Mail`, `Fcm` | Email via PHPMailer, Firebase Cloud Messaging push notifications |
| Remote & system | `Instance\FTPClient`, `Instance\Cron`, `CommandExecutor` | FTP/FTPS, cron jobs, shell commands |
| Documents & builds | `Instance\HTMLDocument`, `Instance\PharBuilder` | Printable HTML documents, PHAR packaging |
| Helpers | `Utils`, `Time`, `Color` | Strings, hashing, JWT, device detection, dates, color lookup |

## Requirements

- PHP 8.0 or newer (some dependencies may require a later version)
- Extensions: `bz2`, `fileinfo`, `ftp`, `mbstring`, `openssl`, `zlib`
- [Composer](https://getcomposer.org/)
- FFmpeg, for features that use php-ffmpeg

## Installation

```bash
composer require senestro/phpfuser
```

Then load Composer's autoloader:

```php
require __DIR__ . '/vendor/autoload.php';
```

## Usage

### Routing

```php
use PHPFuser\Route;

Route::get('/', function () {
    echo 'Home';
});

Route::group('/api', function () {
    Route::get('/users', [UserController::class, 'index']);
    Route::get('/users/{id}', [UserController::class, 'show']);
});

Route::run();
```

For Apache, `Route::getRouteHtaccessData()` returns the bundled `.htaccess` rules.

### CSRF protection

```php
use PHPFuser\Csrf;

$token = Csrf::generateToken('login-form', minutes: 10);

if (Csrf::validateToken('login-form', $submittedToken)) {
    // Process the request
}
```

### Two-factor authentication

```php
use PHPFuser\Instance\MultiAuth;

$auth = new MultiAuth();
$key = $auth->generateKey(); // Store this for the user

$qr = $auth->createBase64Image('john', 'example.com', 'MyApp', $key);

if ($auth->isCodeValid($key, $userCode)) {
    // Code accepted
}
```

### Files and archives

```php
use PHPFuser\File;
use PHPFuser\Archive;

File::createDir(__DIR__ . '/storage');
File::saveContentToFile(__DIR__ . '/storage/app.log', 'Started', append: true, newline: true);

$content = File::getFileContent(__DIR__ . '/storage/app.log');

Archive::createZip('backup', [__DIR__ . '/storage'], __DIR__ . '/backups');
```

### Images

```php
use PHPFuser\Image;

Image::resize('photo.jpg', 800, 600);
Image::greyscale('photo.jpg', replace: true);
```

### QR codes

```php
use PHPFuser\QrCode;

$dataUri = QrCode::create('https://example.com', size: 400);
echo '<img src="' . $dataUri . '" alt="QR code">';
```

### Email

```php
use PHPFuser\Instance\Mail;

$mail = new Mail($config);
$sent = $mail->sendMail('from@example.com', 'to@example.com', 'Hello', 'Message body');
```

### Push notifications (FCM)

```php
use PHPFuser\Fcm;

$token = Fcm::getAccessToken('/path/to/service-account.json');
$result = Fcm::send($token, 'project-id', $deviceToken, 'Title', 'Body');
```

### FTP

```php
use PHPFuser\Instance\FTPClient;

$ftp = new FTPClient();
$ftp->connect('ftp.example.com');
$ftp->login('username', 'password');
$ftp->uploadFile('/local/report.pdf', '/public_html/files');
$ftp->disconnect();
```

### Utilities

```php
use PHPFuser\Utils;
use PHPFuser\Time;

$hash = Utils::hashString('secret');
$ok   = Utils::hashVerified('secret', $hash);

echo Utils::formatSize(5242880);
echo Time::greeting('John');
```

## Project structure

```
PHPFuser/
├── assets/          # Fonts, captcha data, plugins, route htaccess
├── src/
│   ├── Dumper/      # QR code output helpers
│   ├── Enum/        # Image option enums
│   ├── Exception/   # Library exceptions
│   ├── Instance/    # Classes you instantiate
│   ├── Trait/       # Image option traits
│   └── *.php        # Mostly static helper classes
├── autoload.php
└── composer.json
```

## Contributing

Issues and pull requests are welcome.

## Author

**John Habila** ([@SenestroDev](https://github.com/SenestroDev)), Senestro88@gmail.com

## License

Released under the [MIT License](LICENSE).
