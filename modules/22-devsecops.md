# Module 22: DevSecOps

**Difficulty:** Hard

## Purpose

- Introduce the concept of DevSecOps
- Introduce Static Application Security Testing (SAST)
- Learn security tools and practices

## Tasks

### Task 1: Create Maven Application

```xml
<!-- pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>devsecops-demo</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <sonar.projectKey>devsecops-demo</sonar.projectKey>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>3.2.0</version>
        </dependency>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.13.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### Task 2: Implement PMD

Add PMD for static code analysis:

```xml
<!-- Add to pom.xml -->
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-pmd-plugin</artifactId>
            <version>3.21.0</version>
            <configuration>
                <rulesets>
                    <ruleset>/category/java/bestpractices.xml</ruleset>
                    <ruleset>/category/java/errorprone.xml</ruleset>
                    <ruleset>/category/java/security.xml</ruleset>
                </rulesets>
                <failOnViolation>true</failOnViolation>
                <printFailingErrors>true</printFailingErrors>
            </configuration>
            <executions>
                <execution>
                    <goals>
                        <goal>check</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

```bash
# Run PMD
mvn pmd:check

# Generate PMD report
mvn pmd:pmd
```

### Task 3: Implement Checkstyle

```xml
<!-- Add to pom.xml plugins -->
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.3.1</version>
    <configuration>
        <configLocation>google_checks.xml</configLocation>
        <consoleOutput>true</consoleOutput>
        <failsOnError>true</failsOnError>
    </configuration>
    <executions>
        <execution>
            <goals>
                <goal>check</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

```bash
# Run Checkstyle
mvn checkstyle:check
```

### Task 4: Setup SonarQube

```bash
# Start SonarQube with Docker
docker run -d \
  --name sonarqube \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_logs:/opt/sonarqube/logs \
  sonarqube:community
```

Add SonarQube plugin to Maven:

```xml
<!-- Add to pom.xml plugins -->
<plugin>
    <groupId>org.sonarsource.scanner.maven</groupId>
    <artifactId>sonar-maven-plugin</artifactId>
    <version>3.10.0.2594</version>
</plugin>
```

```bash
# Run SonarQube analysis
mvn sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=YOUR_TOKEN
```

### Task 5: Create Strict Quality Gate

In SonarQube UI:

1. Go to Quality Gates
2. Create new gate "Strict"
3. Add conditions:
   - Coverage < 80% = Fail
   - Duplicated Lines > 3% = Fail
   - Maintainability Rating worse than A = Fail
   - Reliability Rating worse than A = Fail
   - Security Rating worse than A = Fail
   - Security Hotspots Reviewed < 100% = Fail

```bash
# Build will fail if quality gate fails
mvn verify sonar:sonar \
  -Dsonar.qualitygate.wait=true
```

### Task 6: Implement Snyk

Add Snyk Maven plugin:

```xml
<!-- Add to pom.xml plugins -->
<plugin>
    <groupId>io.snyk</groupId>
    <artifactId>snyk-maven-plugin</artifactId>
    <version>2.2.0</version>
    <executions>
        <execution>
            <id>snyk-test</id>
            <goals>
                <goal>test</goal>
            </goals>
        </execution>
        <execution>
            <id>snyk-monitor</id>
            <goals>
                <goal>monitor</goal>
            </goals>
        </execution>
    </executions>
    <configuration>
        <apiToken>${SNYK_TOKEN}</apiToken>
        <failOnSeverity>high</failOnSeverity>
    </configuration>
</plugin>
```

```bash
# Run Snyk scan
export SNYK_TOKEN=your-token
mvn snyk:test

# Fail build on high severity vulnerabilities
mvn snyk:test -DfailOnSeverity=high
```

### Task 7: Explain Least Privilege (15 min presentation)

**Key Points to Cover:**

1. **Definition**: Users/services should only have minimum permissions needed

2. **Kubernetes Examples**:
   - Use ServiceAccounts with minimal RBAC
   - Avoid running as root
   - Use SecurityContext

```yaml
# Example: Pod with least privilege
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    fsGroup: 2000
  containers:
    - name: app
      image: myapp
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
```

3. **AWS Examples**:
   - Use IAM roles with minimal policies
   - Avoid using root account
   - Use temporary credentials

### Task 8: CIS Benchmark with kube-bench

```bash
# Run kube-bench on your cluster
kubectl apply -f https://raw.githubusercontent.com/aquasecurity/kube-bench/main/job.yaml

# Get results
kubectl logs job.batch/kube-bench

# Or run directly
docker run --rm -v `pwd`:/host aquasec/kube-bench:latest
```

Review and address findings:

- Fix FAIL items
- Review WARN items
- Document exceptions for INFO items

### Task 9: Explain Chaos Engineering (15 min presentation)

**Key Points to Cover:**

1. **Definition**: Deliberately inject failures to test system resilience

2. **Principles**:

   - Build hypothesis around steady state
   - Vary real-world events
   - Run experiments in production
   - Automate experiments
   - Minimize blast radius

3. **Tools**:

   - Chaos Monkey (Netflix)
   - Litmus Chaos
   - Chaos Mesh
   - Gremlin

4. **Example Experiments**:
   - Pod failures
   - Network latency
   - Node failures
   - Resource exhaustion

```yaml
# Example: Litmus Chaos experiment
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: pod-delete-chaos
spec:
  appinfo:
    appns: default
    applabel: "app=myapp"
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: "30"
            - name: CHAOS_INTERVAL
              value: "10"
```

## Success Criteria

- [ ] Maven application created
- [ ] PMD implemented and running
- [ ] Checkstyle implemented and running
- [ ] SonarQube running and analyzing code
- [ ] Strict quality gate configured and demonstrated
- [ ] Snyk implemented and failing on vulnerabilities
- [ ] Least privilege presentation delivered
- [ ] CIS benchmark executed on Kubernetes cluster
- [ ] Chaos engineering presentation delivered
