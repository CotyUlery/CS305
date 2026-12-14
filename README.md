# CS305# Artemis Financial – Portfolio Reflection

## Project Overview

Artemis Financial was my client for this project. The company is a financial-planning organization that needed assistance improving the security of its software application. The main issue was ensuring that sensitive information could be transmitted securely and that the application followed secure software development practices. My task was to identify security concerns, implement secure coding practices, and improve the application's ability to protect data through encryption-related technologies, secure communications, and data integrity verification.

## Reflection on Secure Software Development

**What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely? What value does software security add to a company's overall well-being?**

I believe I did well identifying areas of the application that needed improvement and implementing security measures to address them. I added SHA-256 checksum functionality to verify data integrity, implemented input validation, and configured HTTPS to provide secure communication between the client and server. I also used constant-time comparison when verifying checksums to help reduce the possibility of timing attacks.

Coding securely is important because software vulnerabilities can expose sensitive information, damage a company's reputation, and create financial and legal consequences. For a company like Artemis Financial, protecting customer information and maintaining trust are especially important. Strong software security helps prevent unauthorized access, reduces the risk of data breaches, and provides customers with greater confidence in the company's services.

**Which part of the vulnerability assessment was challenging or helpful to you?**

One of the most helpful parts of this project was learning how different security measures work together to protect an application. Understanding the difference between encryption and hashing was particularly valuable. I learned that SHA-256 is a one-way hashing algorithm used to verify data integrity rather than encrypt information that can later be decrypted. Configuring HTTPS and generating an SSL certificate also helped me better understand how secure communication works. One challenging aspect was configuring and verifying the security features while working with the application's existing code and development environment.

**How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?**

I increased security by implementing multiple layers of protection rather than relying on a single security measure. These included HTTPS with TLS, an SSL certificate, SHA-256 checksum verification, input validation, and constant-time digest comparisons. I also incorporated OWASP Dependency-Check to identify potentially vulnerable software dependencies.

In future projects, I would continue using tools such as OWASP Dependency-Check, along with vulnerability databases and secure coding guidelines, to identify and evaluate security risks. I would prioritize vulnerabilities based on their severity, potential impact, and exploitability before selecting appropriate mitigation techniques.

**How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?**

I focused on using established Java and Spring security features rather than creating custom cryptographic functionality. I implemented validation to reject blank, oversized, or improperly formatted input and used Java's MessageDigest functionality to generate SHA-256 checksums. I also used MessageDigest.isEqual() to compare digest values more securely.

I included positive and negative checksum verification examples to demonstrate that valid checksums were accepted and invalid checksums were rejected. I also configured HTTPS and included OWASP Dependency-Check as part of the security assessment process.

The project environment did have limitations that prevented me from fully verifying every test. Specifically, the environment lacked an installed Maven distribution and outbound network access, which prevented the Maven wrapper from downloading Maven. As a result, compilation, JUnit execution, live browser verification, and a fully updated OWASP vulnerability scan still needed to be completed in a network-enabled environment. I would perform these additional checks after refactoring to confirm that no new vulnerabilities were introduced.

**What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?**

Some of the most useful tools and resources I worked with were Java, Spring Boot, Maven, Java Keytool, HTTPS, TLS, SHA-256, and OWASP Dependency-Check. I also gained experience with input validation, secure checksum comparisons, SSL certificate generation, and configuring secure application properties.

These tools and practices will be useful in future programming assignments because they provide a foundation for developing applications that are both functional and secure. I also learned the importance of regularly checking dependencies, keeping software updated, protecting sensitive credentials, and testing applications after making changes.

**What might you show future employers from this assignment?**

I would include my completed Artemis Financial Practices for Secure Software Report in my GitHub portfolio. This project demonstrates my ability to examine an existing application, identify security improvements, implement secure coding practices, and document the reasoning behind security decisions.

I would particularly highlight the SHA-256 checksum implementation, HTTPS configuration, SSL certificate generation, input validation, and use of OWASP Dependency-Check. These examples demonstrate my understanding of software security principles and my ability to apply them to an actual development project. I believe this assignment provides a good example of my developing skills in secure software development, vulnerability assessment, and technical documentation.
