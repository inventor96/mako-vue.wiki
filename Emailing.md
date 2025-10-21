The `Email` model can be made available in your Mako-Vue application via dependency injection or by directly instantiating it where needed. The `EmailUser` class can be used to represent a recipient based on a `User` model. Here's a simple example of how to use the `Email` model to send an email:

```php
use app\models\Email;
use app\models\EmailUser;

class MyClass extends Controller
{
	public function sendTestEmail(Email $email)
	{
		$user = ...; // Get a user instance
		$email->send(
			[EmailUser::from($user)],
			'Test Email Subject',
			'<p>This is the body of the test email.</p>',
		);
	}

	public function sendTestTemplatedEmail(Email $email)
	{
		$user = ...; // Get a user instance
		$email->sendTemplate(
			[EmailUser::from($user)],
			'test_template', // Path to the email template relative to `app/resources/views/emails/`
			'Test Templated Email Subject',
			[
				'name' => $user->name,
				'link' => 'https://example.com/verify',
			],
		);
	}
}
```

## PHPMailer Adapter
The `PHPMailer` adapter integrates the [PHPMailer](https://github.com/PHPMailer/PHPMailer) library for sending emails. 

### Configuration
To use the `PHPMailer` adapter, you need to configure it in your Mako application's configuration files, located at `app/config/email.php` (or the respective environment-specific configuration file). This typically involves setting the SMTP server details, authentication credentials, and other relevant options.

Here's an example configuration:

```php
return [
	'from_name' => 'MakoVue',
	'from_email' => 'noreply@makovue.test',
	//'use_mail' => true, // Uncomment to use the default mail() function instead of SMTP
	'host' => 'smtp.example.com',
	'port' => 465,
	'encryption' => PHPMailer::ENCRYPTION_SMTPS,
	'auth' => true,
	'username' => 'noreply@makovue.test',
	'password' => 'MySecurePassword',
];
```