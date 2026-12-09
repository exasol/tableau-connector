# Tableau Connector 1.0.14, released 2026-??-??

Code name: Fix vulnerabilities in test dependencies

## Summary

This update fixes security findings in test dependencies.

## Security

This release fixes following vulnerabilities in test dependencies:

* #152: CVE-2026-103606 (weak hash) in dependency `org.bouncycastle:bcpkix-jdk18on:jar:1.86:test`
* #153: CVE-2026-103610 (inefficient algorithm) in dependency `org.bouncycastle:bcpkix-jdk18on:jar:1.86:test`
* #154: CVE-2026-103615 (inconsistent input validation) in dependency `org.bouncycastle:bcpkix-jdk18on:jar:1.86:test`
* #155: CVE-2026-103617 (improper certificate revocation checks) in dependency `org.bouncycastle:bcpkix-jdk18on:jar:1.86:test`
* #149: CVE-2026-118042 (hash flooding) in dependency `com.google.guava:guava:jar:33.7.2-jre:test`
* CVE-2026-142546 (unbounded resource allocation) in dependency `com.fasterxml.jackson.core:jackson-databind:jar:2.22.4:test`
* #163: CVE-2026-132043 (number parsing race condition) in dependency `org.eclipse:yasson:jar:3.0.4:test`
* CVE-2026-137408 (uncontrolled resource consumption) in dependency `org.eclipse:yasson:jar:3.0.4:test`
* #151: CVE-2026-119078 (identical derived keys) in dependency `commons-codec:commons-codec:jar:1.19.0:test`
* #156: CVE-2026-103611 (inefficient algorithm) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #157: CVE-2026-103612 (improper signature verification) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #158: CVE-2026-103613 (incomplete cleanup) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #159: CVE-2026-103614 (information exposure through discrepancies) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #160: CVE-2026-103616 (information exposure through discrepancies) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #161: CVE-2026-103617 (improper certificate revocation checks) in dependency `org.bouncycastle:bcprov-jdk18on:jar:1.86:test`
* #147: CVE-2026-116486 (class loader type confusion) in dependency `org.objenesis:objenesis:jar:3.3:test`

## Dependency Updates

### JDBC Kerberos Setup Tests

#### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`

### Tableau Server GUI Tests

#### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`

### Exasol Connector for Tableau

#### Plugin Dependency Updates

* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.8.0` to `5.8.2`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`

### Javascript-test

#### Development Dependency Updates

* Updated `fast-xml-parser:^5.11.2` to `^5.12.1`
