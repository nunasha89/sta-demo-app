# Security

Security rules for this repository. Marked blocks are maintained by Harness remediation. Text outside those blocks is left as written.


<!-- harness-remediation:sec-confine-user-paths -->
### sec-confine-user-paths — Confine user-supplied file names to their base directory

Resolve request-supplied file names with path.resolve against the intended directory and reject any result that is not inside it (startsWith(baseDir + path.sep)) with a 400. Never join req.query values directly into a file path.
<!-- /harness-remediation -->
