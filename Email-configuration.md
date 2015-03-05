To set-up outgoing email, as used by the [[email task]], use the `Configuration` API to configure the email service.

For example, to send outgoing mail via the GMail SMTP server:

```java
Configuration configuration = new MemoryConfiguration();
configuration.get(EmailServiceImpl.class)
  .host("smtp.gmail.com")
  .ssl()
  .tls()
  .connectionTimeoutSeconds(60l)
  .authenticate("youraccount@gmail.com", "••••••••");
```

The `EmailServiceImpl` methods, such as `host` and `ssl`, override or set the default values.

You can use your own preferred mechanism to externalise configuration values instead of hard-coding them, such as reading environment variables and using a properties file to specify defaults.
