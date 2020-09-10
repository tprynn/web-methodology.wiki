
> *OWASP – A6:2017*

## Network Configuration

### Non-web applications and alternate endpoints

Scan for network services and alternate endpoints using [`nmap`](https://nmap.org/). No extraneous services should be externally accessible on the server.

### TLS configuration

Scan for TLS misconfigurations using a tool like [`sslyze`](https://github.com/nabla-c0d3/sslyze) or [`testssl.sh`](https://testssl.sh/).

### Certificate Validity

All web applications should be deployed with a valid TLS certificate signed by a globally-trusted or corporate Certificate Authority (CA). Wildcard certificates should be avoided (see [*Wildcard Certs, Not Quite The Star* by Sean Wright](https://blog.sean-wright.com/wildcard-certs-not-quite-the-star/)).

## Dependencies and patching

> *OWASP – A9:2017*

Enumerate software versions for all dependencies. Check for known vulnerabilities in third-party software using databases such as [CVE Details](https://www.cvedetails.com/), or with automatic checkers like [`nsp` for Node](https://nodesecurity.io/opensource) or [`bundle-audit` for Ruby](https://github.com/rubysec/bundler-audit).

## Infrastructure

Check whether supporting systems such as databases are exposed to the Internet by scanning the relevant IP addresses, hostnames, or ports from an unprivileged network. Any such services should be firewalled.

### Administrative endpoints

Attempt to browse to and login to administrative endpoints from an unprivileged network. Best practice for administrative functionality is to restrict public access, for example by only being accessible over a secure VPN. If standard administrative functionality is discovered (e.g. Apache Tomcat's Manager), check that default credentials are not in use.

### Firewalls

If the application is intended to be accessed through a load-balancer, security service, or other proxy, it should not be directly accessible. Attempt to navigate directly to the application to verify that this functionality cannot be bypassed.


## Global Web Application Configuration

### Cookie security

Verify that cookies are flagged `HTTPOnly` and `Secure` (unless
reasonably required to be otherwise).

If possible, cookies should make use of the [`SameSite`
attribute](https://www.owasp.org/index.php/SameSite), which provides
significant protections against CSRF attacks. As of September 2018,
recent versions of all major browsers support this attribute (see
<https://caniuse.com/#feat=same-site-cookie-attribute>).

### Security headers

Verify that the following HTTP headers are returned on all responses:

-   [`Strict-Transport-Security`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security)
-   [`X-Frame-Options: SAMEORIGIN`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options)
-   [`Content-Type-Options: nosniff`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options)

The [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) and
[Referrer Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy)
headers should also be audited.

### Content-Type

Every HTTP response should contain a Content-Type header specifying the
correct, valid [MIME type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types).



## Next Section

Continue to [[Design]].