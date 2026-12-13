<!-- SPDX-License-Identifier: LGPL-3.0-only -->
<!-- SPDX-FileCopyrightText: Copyright (C) 2026 mplx <mplx@jennifer-lang.dev> -->

# Google and Microsoft presets

A preset is an `oauth.Config` with the provider's token, device and
authorization endpoints filled in. Use it with the bundled module's flows:
`oauth.deviceStart` and `oauth.deviceWait` for a user signing in from a
terminal, `oauth.authorize` / `awaitCode` / `exchangeCode` for a browser
sign-in, `oauth.refresh` to keep a token alive, `oauth.clientCredentials` for
an application acting as itself.

For Google™, or an Entra™ ID tenant named by its GUID, `oauth.discover` gives
the same endpoints from the provider's metadata. The Microsoft™ preset is still
needed for `common`, `organizations`, `consumers` and a tenant named by a
domain: their metadata names a placeholder issuer or the tenant's GUID, which
`discover` refuses because it is not the issuer asked for.

## Google

Gmail™, Calendar and most Google APIs need the browser sign-in: Google's device
flow allows only a short list of scopes (`openid`, `email`, `profile`,
`drive.file`, `drive.appdata` and some YouTube™ ones). Use an OAuth client of
the type "Desktop app"; Google accepts any loopback port as its redirect.

```jennifer
use httpd;
use io;

def cfg as oauth.Config init oauthext.google($clientId, $clientSecret,
    "https://mail.google.com/");
def srv as httpd.Server init httpd.listen("127.0.0.1:0");
def req as oauth.AuthRequest init oauth.authorizeParams($cfg,
    "http://" + httpd.address($srv) + "/callback",
    {"access_type": "offline", "prompt": "consent"});
io.printf("open %s\n", $req.url);
def tok as oauth.Token init oauth.exchangeCode($cfg, $req, oauth.awaitCode($req, $srv));
httpd.shutdown($srv);
```

Google issues a refresh token only when asked for offline access
(`access_type=offline`), and on a later sign-in only with `prompt=consent`;
without them `tok.refreshToken` is empty and `oauth.refresh` has nothing to
trade.

For the scopes the device flow allows, an OAuth client of the type "TVs and
Limited Input devices" signs in from a terminal:

```jennifer
use io;

def cfg as oauth.Config init oauthext.google($clientId, $clientSecret, "openid email");
def dev as oauth.DeviceAuth init oauth.deviceStart($cfg);
io.printf("visit %s and enter %s\n", $dev.verificationUri, $dev.userCode);
def tok as oauth.Token init oauth.deviceWait($cfg, $dev);
```

A server that runs the sign-in for another program, handing out the user
code while the other side waits, polls with `oauth.devicePoll`: one request,
no waiting, and the provider's error code in the result. For a browser
sign-in whose PKCE verifier the other side made, it trades the code with
`oauth.exchangeCodeRaw`. The bundled module's guide covers both under
"Relaying a sign-in".

For a program with no user at all, use a [service account](service-accounts.md)
instead.

## Microsoft

```jennifer
def cfg as oauth.Config init oauthext.microsoft("common", $clientId, "",
    "https://outlook.office.com/IMAP.AccessAsUser.All offline_access");
```

The tenant is `common` (work, school and personal accounts), `organizations`,
`consumers`, the tenant's GUID or one of its domains
(`contoso.onmicrosoft.com`). Anything else is refused, since it becomes part of
the endpoint URL. A public client (device flow) has no secret: pass `""`. Ask
for `offline_access` to get a refresh token.

### National clouds

A tenant in one of Microsoft's national clouds signs in on that cloud's login
host. `microsoftWith` takes it as an option; `microsoft` is `microsoftWith`
with `MicrosoftOptions{}`, the global service:

```jennifer
def cfg as oauth.Config init oauthext.microsoftWith("contoso.onmicrosoft.us", $clientId, "",
    "https://graph.microsoft.us/.default offline_access",
    oauthext.MicrosoftOptions{loginHost: oauthext.MICROSOFT_LOGIN_US_GOVERNMENT});
```

| Cloud | Constant | Login host |
|---|---|---|
| global service | `MICROSOFT_LOGIN_GLOBAL` | `login.microsoftonline.com` |
| US Government (GCC High, DoD) | `MICROSOFT_LOGIN_US_GOVERNMENT` | `login.microsoftonline.us` |
| China, operated by 21Vianet | `MICROSOFT_LOGIN_CHINA` | `login.partner.microsoftonline.cn` |

The hosts are those of Microsoft's identity platform documentation; its Graph
documentation names `login.chinacloudapi.cn` for China, and any bare host name
is taken. A scheme, port or path is refused, as is a tenant `microsoft` would
refuse.

Only the login side moves. The API hosts and scopes differ per cloud too
(Microsoft Graph is `graph.microsoft.us` for GCC High, `dod-graph.microsoft.us`
for DoD), and the program or the deck using the token sets those. Data of
personal Microsoft accounts is served only by the global service.

## Mail

A token for the mail scopes - Google's through the browser sign-in,
Microsoft's through either flow - signs in to IMAP and SMTP through SASL
XOAUTH2 with the bundled `sasl` module:

```jennifer
import "sasl.j" as sasl;

def xoauth as string init sasl.bearer("ada@example.com", $tok.accessToken);
```
