
[DevSecOps - Addressing Security Challenges in a Fast Evolving Landscape White Paper](https://www.cisco.com/c/en/us/solutions/collateral/executive-perspectives/devsecops-addressing-security-challenges.html)

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9abc5066-0571-42ee-839e-face71e542a8" />

## Software Security

- SAST - Static Application Security Testing
- DAST - Dynamic Application Security Testing

| | SAST (Static) | DAST (Dynamic)
-- | -- | --
**Testing Approach** | White-box (inside-out) | Black-box (outside-in)
**How** |Scan source code without executing | Simulate attacks by interacting with running
**Visibility** | Full access to source code/binaries | No access to source code needed
**When it occurs** | Early in the SDLC (coding/build) | Later in the SDLC (testing/prod)
**Vulnerabilities** | Code-level flaws (e.g., hardcoded secrets) | Runtime flaws (e.g., server configs)
**Tools** | [SonarQube](https://www.sonarsource.com/products/sonarqube/), [FindSecurityBugs](https://find-sec-bugs.github.io/) and [Snyk Code](https://snyk.io/product/snyk-code/) | [OWASP ZAP](https://www.zaproxy.org/), [Burp Suite](https://portswigger.net/burp), and [StackHawk](https://www.stackhawk.com/)

- Fuzzing Testing

| | Fuzzing
-- | --
**How** | Bombard a program with invalid, unexpected, or random data as inputs
**Goal** | Trigger crashes, memory leaks, or failing code assertions to uncover hidden bugs and security vulnerabilities
**Tools** | [Mutiny](https://www.talosintelligence.com/mutiny_fuzzer)