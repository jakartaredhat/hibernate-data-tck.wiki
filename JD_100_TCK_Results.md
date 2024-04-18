# Certification Request
Issue: https://github.com/jakartaee/data/issues/714

### Organization

Red Hat

### Implementation

HIbernate 6.6.0.X

### Specification

Jakarta Data 1.0

### Technology Compatibility Kit (TCK)

Jakarta Data 1.0.0 TCK (TBD)

### Technology Compatibility Kit (TCK) Validation

TBD

### Technology Compatibility Kit (TCK) Results

https://github.com/jakartaredhat/hibernate-data-tck/wiki/JD_100_TCK_Results

```
starksm@Scotts-Mac-Studio runner-web % mvn test
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------< org.hibernate:hiberate-data-tck-web-runner >-------------
[INFO] Building Hibernate Jakarta Data TCK Web Runner 1.0
[INFO]   from pom.xml
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.823 s -- in ee.jakarta.tck.data.core.cdi.CDITests
…
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.000 s -- in ee.jakarta.tck.data.standalone.signature.SignatureTests
…
[INFO] Tests run: 73, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.782 s -- in ee.jakarta.tck.data.standalone.entity.EntityTests
…
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.547 s -- in ee.jakarta.tck.data.standalone.persistence.PersistenceEntityTests
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.011 s -- in ee.jakarta.tck.data.web.transaction.PersistenceTests
…
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.860 s -- in ee.jakarta.tck.data.web.example.ComplexServletTests
…
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.168 s -- in ee.jakarta.tck.data.web.validation.ValidationTests
…
[INFO] Results:
[INFO] 
[INFO] Tests run: 99, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  20.998 s
[INFO] Finished at: 2024-04-18T16:35:21-06:00
[INFO] ------------------------------------------------------------------------
```


### Additional Specification Requirements

None

### Java Runtime(s)

openjdk version "17.0.4.1" 2022-08-12
OpenJDK Runtime Environment Temurin-17.0.4.1+1 (build 17.0.4.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.4.1+1 (build 17.0.4.1+1, mixed mode

openjdk version "21.0.1" 2023-10-17 LTS
OpenJDK Runtime Environment Temurin-21.0.1+12 (build 21.0.1+12-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.1+12 (build 21.0.1+12-LTS, mixed mode)

### Environments

starksm@Scotts-Mac-Studio arq % uname -a
Darwin Scotts-Mac-Studio.local 21.6.0 Darwin Kernel Version 21.6.0: Mon Feb 19 20:25:23 PST 2024; root:xnu-8020.240.18.707.4~1/RELEASE_ARM64_T6000 arm64

### Eclipse Foundation Technology Compatibility Kit License (EFTL)

- [X] By checking this box I acknowledge that the organization I represent accepts the terms of the [EFTL](https://www.eclipse.org/legal/tck.php)

### TCK Requirements and Compatibility

- [X] By checking this box I attest that all TCK requirements have been met, including any compatibility rules.

# Java SE 17 Results
```bash
starksm@Scotts-Mac-Studio runner-web % $JAVA_HOME/bin/java -version                                            
openjdk version "17.0.4.1" 2022-08-12
OpenJDK Runtime Environment Temurin-17.0.4.1+1 (build 17.0.4.1+1)
OpenJDK 64-Bit Server VM Temurin-17.0.4.1+1 (build 17.0.4.1+1, mixed mode)
starksm@Scotts-Mac-Studio runner-web % mvn test
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------< org.hibernate:hiberate-data-tck-web-runner >-------------
[INFO] Building Hibernate Jakarta Data TCK Web Runner 1.0
[INFO]   from pom.xml
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.823 s -- in ee.jakarta.tck.data.core.cdi.CDITests
…
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.000 s -- in ee.jakarta.tck.data.standalone.signature.SignatureTests
…
[INFO] Tests run: 73, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.782 s -- in ee.jakarta.tck.data.standalone.entity.EntityTests
…
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.547 s -- in ee.jakarta.tck.data.standalone.persistence.PersistenceEntityTests
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.011 s -- in ee.jakarta.tck.data.web.transaction.PersistenceTests
…
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.860 s -- in ee.jakarta.tck.data.web.example.ComplexServletTests
…
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.168 s -- in ee.jakarta.tck.data.web.validation.ValidationTests
…
[INFO] Results:
[INFO] 
[INFO] Tests run: 99, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  19.918 s
[INFO] Finished at: 2024-04-18T17:41:38-05:00
[INFO] ------------------------------------------------------------------------

```

# Java SE 21 Results

```bash
starksm@Scotts-Mac-Studio runner-web % $JAVA_HOME/bin/java -version
openjdk version "21.0.1" 2023-10-17 LTS
OpenJDK Runtime Environment Temurin-21.0.1+12 (build 21.0.1+12-LTS)
OpenJDK 64-Bit Server VM Temurin-21.0.1+12 (build 21.0.1+12-LTS, mixed mode)
starksm@Scotts-Mac-Studio runner-web % mvn test
[INFO] Scanning for projects...
[INFO] 
[INFO] -------------< org.hibernate:hiberate-data-tck-web-runner >-------------
[INFO] Building Hibernate Jakarta Data TCK Web Runner 1.0
[INFO]   from pom.xml
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 5.823 s -- in ee.jakarta.tck.data.core.cdi.CDITests
…
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 6.000 s -- in ee.jakarta.tck.data.standalone.signature.SignatureTests
…
[INFO] Tests run: 73, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.782 s -- in ee.jakarta.tck.data.standalone.entity.EntityTests
…
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.547 s -- in ee.jakarta.tck.data.standalone.persistence.PersistenceEntityTests
…
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.011 s -- in ee.jakarta.tck.data.web.transaction.PersistenceTests
…
[INFO] Tests run: 3, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.860 s -- in ee.jakarta.tck.data.web.example.ComplexServletTests
…
[INFO] Tests run: 8, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.168 s -- in ee.jakarta.tck.data.web.validation.ValidationTests
…
[INFO] Results:
[INFO] 
[INFO] Tests run: 99, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  20.998 s
[INFO] Finished at: 2024-04-18T16:35:21-06:00
[INFO] ------------------------------------------------------------------------
```
