POST /api/send-email/   _(note the trailing slash!)_

```
{
  url: string -> url of shared model
  name: string -> name of sender of model
  email: string -> emails to send link to (comma separated if multiple)
}
```