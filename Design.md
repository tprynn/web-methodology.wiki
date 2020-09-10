## User Data and Privacy

### Encryption

Sensitive and private user content, such as images or videos, should be
encrypted before being stored. Employee or developer access to user
content should be restricted.

### Metadata and tracking

Avoid collecting unnecessary metadata about users, such as location,
network information, or usage activity. Privacy violations that result
from leakage or theft of this information can be avoided by not
collecting it in the first place.

Limit user data transmission to third parties. If possible, anonymize
all tracking data gathered from users.

## Development Practices

### Dead code

Remove dead code from the source repository in a timely manner. Dead or
unmaintained code represents the potential for vulnerabilities when
developer expectations about the surrounding code change, or when
vulnerable dead code is copied to an active location.

### Information disclosure

Search for functionality and public comments or documentation that
discloses unnecessary data about the development process,
infrastructure, or developers. Restrict this information to prevent
attackers from discovering weaknesses such as outdated software versions
or from performing targeted attacks on developers.

### Application secrets

Source code repositories should not contain secrets such as passwords
and certificates for the application. Instead, store these in a separate
location with appropriate access controls. This prevents malicious
access to the source repository (for example, through theft of a
developer's machine or credentials) from resulting in a compromise of
the application.

### Backdoors

The application should not contain any hard-coded secrets or hidden,
"backdoor" routes that allow developer or company access. These routes
should be removed or have strong access controls applied.

### Logging and Monitoring

> *OWASP – A10:2017*

All security-relevant systems should maintain logging of actions on the system. Without logs, identifying malicious action can be impossible. Further, logs should be straightforward for employees to audit, which helps to catch instances of unexpected behavior that indicates an attack.

Explicit logging and auditing of administrative actions should also be considered. If an administrative account is compromised, or an incorrect action is taken, these types of logs help to track down the extent of the issue. Systems which track administrative actions should maintain an immutable log of such actions.

## Information Disclosure

### Error handling

Attempt to induce uncaught errors in the application by submitting
invalid parameters, or invalid combinations of valid parameters. Check
that error messages do not include sensitive data or disclose
information about application internals such as stack traces and file
names.

### Client requests

Audit proxied requests for the inclusion of sensitive data, and verify
that sensitive data is never sent in the URL. Sensitive data should only
be sent to the server in the message body, which helps to avoid that
data being unexpectedly logged outside of known locations, or leaked to
third parties.

### Server responses

Audit proxied responses for the presence of sensitive data such as
server objects, internal identifiers, or accidental source code
disclosure.

## Next Section

Continue to [[Authentication]].