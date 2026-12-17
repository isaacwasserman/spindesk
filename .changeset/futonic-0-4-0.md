---
"@spindesk/core": minor
---

Update futonic to `0.4.0`.

`createSpindesk` takes a new `baseUrl` option: the public URL of the service's mount, for example `https://app.example.com/api/servicedesk`. When you set it, `createHandler()` gets its `basePath` from the URL path, so the `createHandler` argument is now optional. Attachment storage also uses `baseUrl`, so `storage.baseUrl` is now optional.

Breaking changes from futonic:

- A `baseUrl` or `storage.baseUrl` that is not an absolute `http(s)` URL makes `createSpindesk` throw. When you set both, they must be equal.
- When you set both `baseUrl` and `basePath`, `basePath` must be the path of `baseUrl`. `createHandler` throws if you set neither.
- Two routes with the same method and path make `createHandler` throw. Before, one route replaced the other.
