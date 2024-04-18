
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
