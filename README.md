# The Third Mountain

General tools for publishing code.

`bin/publish-apk` deploys a built Android APK to a Cloudflare-managed HTTPS
download URL. It requires Python 3, an authenticated Wrangler or `npx`, and
access to the Cloudflare zone.

```sh
bin/publish-apk app.apk https://downloads.example.com/android/app.apk --zone example.com
```

Set `--name` to reuse a specific Cloudflare Worker. Set `ROOT_WRANGLER` to
select a Wrangler executable explicitly.
