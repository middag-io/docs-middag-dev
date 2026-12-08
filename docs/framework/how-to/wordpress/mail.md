---
title: 'wordpress adapter — Mail'
---

# Send email through `wp_mail`

**Goal:** send email from your plugin with Symfony Mailer, delivered by WordPress's `wp_mail()`, and build messages from PHP templates in your plugin with the active theme as a fallback.

**Prerequisites:**

- A plugin with a kernel ([Getting started](../../tutorials/wordpress/getting-started)).
- A site that can deliver mail. `wp_mail()` uses PHP `mail()` unless an SMTP plugin or a `phpmailer_init` hook configures another transport.

You write no binding. The adapter registers `Mail\WpMailTransport` as the mailer transport of the plugin's container, and the framework binds Symfony's `Mailer` over it, so your code depends on `Symfony\Component\Mailer\MailerInterface` and `Symfony\Component\Mime\Email` only.

| Class | Use it for |
| --- | --- |
| Symfony `MailerInterface` | sending an `Email` |
| `Mail\WpMailTransport` | the transport underneath: one `wp_mail()` call per message |
| `Mail\EmailTemplateBuilder` | building an `Email` body from a template of your plugin or the theme |

## 1. Send a message

```php
<?php

declare(strict_types=1);

namespace Acme\Notes\Mail;

use Symfony\Component\Mailer\MailerInterface;
use Symfony\Component\Mime\Address;
use Symfony\Component\Mime\Email;

final readonly class NoteMailer
{
    public function __construct(
        private MailerInterface $mailer,
    ) {}

    public function sendReminder(string $to, string $title): void
    {
        $this->mailer->send((new Email())
            ->from(new Address('notes@example.org', 'Acme Notes'))
            ->to($to)
            ->replyTo('support@example.org')
            ->subject('Reminder: ' . $title)
            ->text("Your note \"{$title}\" is still open.")
            ->html('<p>Your note <strong>' . esc_html($title) . '</strong> is still open.</p>'));
    }
}
```

How the transport maps an `Email` onto `wp_mail()`:

| `Email` | `wp_mail()` |
| --- | --- |
| To, Cc, Bcc | the recipients and the `Cc:` and `Bcc:` headers |
| From, Reply-To | `From:` and `Reply-To:` headers; Symfony requires a From address |
| HTML body | the message, with `Content-Type: text/html; charset=UTF-8`; a text body beside it becomes PHPMailer's `AltBody` |
| text body only | the message, with `Content-Type: text/plain; charset=UTF-8` |
| other headers (`List-Unsubscribe`, `X-...`) | passed through unchanged |
| attachments | file paths; an in-memory attachment is written to a temporary file and deleted after the call |

`send()` throws Symfony's `TransportException` when `wp_mail()` returns `false`, with the message of WordPress's `wp_mail_failed` error. Nothing is partly sent: one `wp_mail()` call carries the whole message.

## 2. Build the body from a template

`EmailTemplateBuilder` is a service of the plugin's container: inject it. Write the template as `templates/emails/note-digest.php` in your plugin. It receives the data you pass as `$view`, and nothing else:

```php
<?php
/** @var array{name: string, count: int} $view */
?>
<p>Hello <?php echo esc_html($view['name']); ?>,</p>
<p>You have <?php echo (int) $view['count']; ?> open notes.</p>
```

An optional `templates/emails/plain/note-digest.php` beside it gives the text body. Build the `Email`, then set the rest and send it:

```php
use Middag\WordPress\Mail\EmailTemplateBuilder;
use Symfony\Component\Mailer\MailerInterface;
use Symfony\Component\Mime\Address;

final readonly class DigestMailer
{
    public function __construct(
        private EmailTemplateBuilder $templates,
        private MailerInterface $mailer,
    ) {}

    public function send(string $to, string $name, int $count): void
    {
        $email = $this->templates->build('note-digest', ['name' => $name, 'count' => $count])
            ->from(new Address('notes@example.com', 'Acme Notes'))
            ->to($to)
            ->subject('Your digest');

        $this->mailer->send($email);
    }
}
```

- `build(string $template, array $data = []): Email` looks for `{plugin}/templates/emails/{template}.php` first, then for `templates/emails/{template}.php` in the active theme. The name matches `[a-z0-9_-]+(/[a-z0-9_-]+)*`, so `digest/weekly` reads `templates/emails/digest/weekly.php`.
- A missing template, or a template that throws, throws `MiddagInfrastructureException`. The builder never returns an empty body.
- Symfony's `Email` needs a From address: without one, `send()` throws before the transport runs. Set it on every message, as above.
- To send the same template to many people, loop over `send()`: there is no bulk method.

## What can go wrong

- **`TransportException` for an inline part.** `Email::embed()` and inline parts are refused before `wp_mail()` runs, because `wp_mail()` cannot carry them on every supported WordPress version. Attach the file normally, or link the image.
- **`TransportException` for an address.** An address of From, To, Cc, Bcc or Reply-To that holds a comma, a quote, a bracket (`[]`, `()` or `<>`), a semicolon, a backslash, whitespace or a control character is refused, because `wp_mail()` splits address headers on commas and ignores quoting, so it would add a recipient. More than one From address is refused too.
- **`TransportException` for a display name.** The From, Reply-To, Cc and Bcc headers are written by the transport, so their names are checked: a name with CR, LF or NUL is refused in any of them, a From name with `<`, `>` or `"` is refused, and a Reply-To, Cc or Bcc name with a comma is refused, because `wp_mail()` splits those headers on commas. A To name is not refused: each To address goes to `wp_mail()` as its own list element, which `wp_mail()` does not split.
- **`TransportException` for the sender.** `wp_mail()` has no return path, so a `Sender` header or an envelope sender (`Envelope::setSender()`) that differs from the From address is refused.
- **`TransportException` for a header.** `Return-Path` and any `Resent-*` header are refused, because a `sendmail -t` delivery may take the return path or the recipients from them; so is a header name with characters other than letters, digits and hyphens, and a header whose encoded value spans more than one line.
- **`TransportException` for an attachment.** The file is not readable, its path contains `..` or a NUL byte, two attachments share a file name, or an in-memory attachment could not be written to a temporary file.
- **`wp_mail() could not send the message to ...: ...`.** WordPress returned `false`. The exception carries PHPMailer's reason; check the SMTP configuration.
- **A template variable is undefined.** Templates see only `$view`. Read `$view['name']`, not `$name`.

## Reference

- [Bridges are native first](../../reference/adapters/wordpress/#bridges-are-native-first): the mail transport among the other ports.
- [Configuration & Identity](../../reference/adapters/wordpress/configuration#component-identity): the plugin directory the template builder reads.
