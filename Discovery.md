
## Background

### Documentation

Obtain any available documentation for the application: component lists, architecture and dataflow diagrams, or API and route descriptions. Review documentation and validate the scope of the assessment.

### Application roles and access

Request access to two accounts per application role, or an account with
the ability to create accounts and modify roles. Ensure testers have
access to all in-scope portions of the application, such as APIs or
administrative functionality.

### Source code

Request source code for all in-scope portions of the application. Note
technologies or frameworks used by the application, and research common
issues in those technologies and in any dependencies. Read source code
to discover how application routes are defined, and enumerate a list of
all application routes.

## Application Mapping

### Traffic and usage

Analyze normal use case functionality and capture the client-server interactions for review. Cover as many routes as possible from those identified in source code or from API and route descriptions provided by the client.

### Spidering

Perform automated spidering of the application and reconcile coverage with routes discovered above. Note routes that accept parameters for later testing. Automated spidering should be used with caution, as the spider may attempt to access resources that might modify application state.

### Client-side protections

Determine if features such as input validation, debug functionality, or access to administrative routes are enforced client-side only. Any feature with impact on the application's security should be validated in the backend.


## Next Section

Continue to [[Configuration]].