# Tableau Connector 1.0.14, released 2026-??-??

Code name: Fixed vulnerability CVE-2026-132043 in org.eclipse:yasson:jar:3.0.4:test

## Summary

This release fixes the following vulnerability:

### CVE-2026-132043 (CWE-362) in dependency `org.eclipse:yasson:jar:3.0.4:test`
In Eclipse Yasson versions 3.0 to 3.0.5, a race condition (CWE-362) exists in the handling of @JsonbNumberFormat. Yasson creates one java.text.NumberFormat instance per annotated property and shares it across all threads that use the same Jsonb instance. NumberFormat is not thread-safe, and the deserializer called parse() on it without synchronization. When multiple threads deserialize concurrently, a thread can receive a numeric value that belongs to another thread's input, receive an incorrect value, or fail with an exception. A remote attacker who can send concurrent requests to an application that deserializes untrusted JSON this way may cause incorrect data to be processed or cause another user's value to be returned. Exploitation requires that the application use @JsonbNumberFormat with a shared Jsonb instance and that the attacker win a timing race. This issue is fixed in version 3.0.6 by synchronizing access to the shared NumberFormat instances.
#### References
* https://guide.sonatype.com/vulnerability/CVE-2026-132043?component-type=maven&component-name=org.eclipse%2Fyasson&utm_source=ossindex-client&utm_medium=integration&utm_content=1.8.1
* http://web.nvd.nist.gov/view/vuln/detail?vulnId=CVE-2026-132043
* https://gitlab.eclipse.org/security/vulnerability-reports/-/work_items/1356

## Security

* #163: Fixed vulnerability CVE-2026-132043 in dependency `org.eclipse:yasson:jar:3.0.4:test`

## Dependency Updates

### JDBC Kerberos Setup Tests

#### Runtime Dependency Updates

* Updated `com.exasol:exasol-jdbc:26.2.10` to `26.2.11`

#### Plugin Dependency Updates

* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`

### Tableau Server GUI Tests

#### Test Dependency Updates

* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Updated `com.fasterxml.jackson.core:jackson-databind:2.22.4` to `2.23.0`
* Updated `org.apache.httpcomponents.core5:httpcore5-h2:5.4.4` to `5.5`
* Updated `org.apache.httpcomponents.core5:httpcore5:5.4.4` to `5.5`
* Updated `org.bouncycastle:bcpkix-jdk18on:1.86` to `1.87`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`
* Updated `org.seleniumhq.selenium:selenium-java:4.51.0` to `4.54.0`

#### Plugin Dependency Updates

* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`

### Exasol Connector for Tableau

#### Plugin Dependency Updates

* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`

### Javascript-test

#### Development Dependency Updates

* Updated `fast-xml-parser:^5.3.3` to `^5.11.2`
* Updated `jest:^30.4.2` to `^30.5.2`
