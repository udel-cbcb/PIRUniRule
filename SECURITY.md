# Security

## Reporting a vulnerability

Please report suspected vulnerabilities privately to the maintainers
(Chuming Chen, chenc@udel.edu) rather than opening a public issue.

## Known dependency advisories

This project tracks Dependabot alerts for its Maven dependencies. The table
below records advisories that are currently accepted, with the reason.

| Advisory | Severity | Package | Status |
| --- | --- | --- | --- |
| CVE-2026-47884 (GHSA-pc63-qcmh-9cmg) | Critical | `org.springframework:spring-webmvc` | Accepted |
| CVE-2026-47890 (GHSA-j9f9-w8pj-32f8) | Critical | `org.springframework:spring-webmvc` | Accepted |

### Spring Framework 6.2.19 (CVE-2026-47884, CVE-2026-47890)

Both advisories affect Spring Framework up to and including 6.2.19; the fix
is only available in Spring Framework 7.0.9 and later. There is no patched
6.2.x release, so remaining on the 6.2 line leaves the alerts open.

They are accepted because neither vulnerable code path is reachable here:

- **CVE-2026-47884** requires the `XsltView` view implementation, which is
  not used anywhere in this codebase.
- **CVE-2026-47890** requires rendering fragments into a Server-Sent Events
  stream. The application has no SSE endpoints (`SseEmitter`,
  `text/event-stream`).

The plan is to move to a patched Spring release when one is available for the
6.2 line; otherwise the Spring 7 migration will resolve both.

### Resolved

- Guava `33.6.0-jre` -> `33.8.0-jre` (GHSA-xxph-c9ww-hj94, deserialization
  memory exhaustion).
- Jackson `2.22.1` -> `2.22.4` (Dependabot alerts #180, #182, #184, #186,
  #188: `Duration`/`XMLGregorianCalendar` parse DoS, quadratic
  forward-reference completion, unbounded raw type ID retention,
  `Comparable` missing from the polymorphic type denylist, and path
  deserialization without a scheme allowlist).
