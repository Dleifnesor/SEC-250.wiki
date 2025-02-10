# Types of encryption

Symmetric encryption

![image](https://github.com/user-attachments/assets/efe64b99-442a-4055-92c5-e386ca889c3e)

### Types of symmetric encryption

AES, blowfish, DES

MODERN SYMMETRIC SYSTEMS

Advanced Encryption Standard (AES): Now the gold standard in symmetric encryption, used globally to protect sensitive data in transit and at rest. AES is robust against various attacks and is approved by the U.S. government for securing classified information.

Data Encryption Standard (DES) and Triple DES: Although DES is largely obsolete due to its vulnerability to brute-force attacks,

 Triple DES still sees use in legacy systems requiring a straightforward upgrade path from DES with an added layer of security.


***

### Asymmetric encryption types:

Rivest Shamir Adleman (RSA): Uses large prime numbers to create keys. RSA is often used for digital signatures and secure communication.
 
Elliptic Curve Cryptography (ECC): Uses a curve diagram to represent points that solve a mathematical equation. ECC is faster and stronger than RSA. 

Diffie-Hellman: A key exchange technique that allows two users to securely exchange public and private keys over an insecure network. 

Digital Signature Standard (DSS): Incorporates the Digital Signature Algorithm (DSA). 

***

### Hash Functions

Hashing is a process by which a unique fixed-size identifier, often called a hash, is generated from data of arbitrary size. Hash functions are mathematical algorithms that produce a hash code or digest by processing the data. The primary attribute of a hash function is that it is a one-way function—data processed through a hash function is practically impossible to reverse-engineer.


***

Cryptography is used for a variety of purposes in cybersecurity, such as

Data encryption: protecting data on databases (you wouldn't want SSN's stored in cleartext)

Secure communications (to both authenticate who sent a message, and if the message itself was altered)

Authentication (making sure that the intended person is receiving data)

Data integrity (hashing files to make sure that the information sent is accurate)
