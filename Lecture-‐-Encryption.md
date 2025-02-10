# Types of encryption

### Symmetric encryption

![image](https://github.com/user-attachments/assets/efe64b99-442a-4055-92c5-e386ca889c3e)

Symmetric Encryption involves a type of encryption where the same key is used for both encrypting and decrypting information. This method relies on shared secret keys, making it essential that all parties securely exchange and store these keys.

Speed: Typically faster than asymmetric encryption due to simpler key management and less computational overhead.

Usage: Ideal for scenarios where large amounts of data need to be encrypted, such as file and database encryption.

Security Risk: The key must remain secret; if compromised, the security of all encrypted data is at risk.

### Symmetric Encryption Algorithms

Symmetric encryption utilizes various algorithms, each with unique features and security levels. Common examples include:
AES (Advanced Encryption Standard): Widely used and considered very secure, with key sizes of 128, 192, and 256 bits.

DES (Data Encryption Standard): An older standard that was commonly used but is now considered less secure due to its shorter key length (56 bits).

3DES (Triple Data Encryption Standard): An evolution of DES that applies the DES cipher algorithm three times to each data block, increasing security.


### Types of symmetric encryption

AES, blowfish, DES

MODERN SYMMETRIC SYSTEMS

Advanced Encryption Standard (AES): Now the gold standard in symmetric encryption, used globally to protect sensitive data in transit and at rest. AES is robust against various attacks and is approved by the U.S. government for securing classified information.

Data Encryption Standard (DES) and Triple DES: Although DES is largely obsolete due to its vulnerability to brute-force attacks,

 Triple DES still sees use in legacy systems requiring a straightforward upgrade path from DES with an added layer of security.


***

### Asymmetric encryption:

Asymmetric encryption, also known as public key cryptography, uses two different but mathematically related keys: one key is used for encryption (public key) and the other for decryption (private key). The public key can be shared with anyone, while the private key must be kept secret. This method allows secure data transmission even over insecure channels and facilitates digital signatures and encryption.

Key Characteristics:

Non-repudiation: It ensures that a party cannot deny the authenticity of their signature on a document or a message.

Authentication: The public key framework supports strong authentication services.

Confidentiality and Integrity: Ensures that messages are confidential and have not been altered in transit. 

### Key Pairs (Public and Private Keys)

Functionality: The public key is used to encrypt messages or verify signatures, and the private key is used to decrypt messages or create signatures.

Security: The strength lies in the difficulty of deriving the private key from the public key, typically involving complex mathematical computations.
Common Algorithms

RSA (Rivest-Shamir-Adleman): One of the earliest public-key systems and widely used for secure data transmission. It's based on the practical difficulty of factoring the product of two large prime numbers.

ECC (Elliptic Curve Cryptography): Offers stronger security with smaller key sizes, making it efficient for use in mobile environments where computing power and storage are limited.


### Asymmetric encryption types:

Rivest Shamir Adleman (RSA): Uses large prime numbers to create keys. RSA is often used for digital signatures and secure communication.
 
Elliptic Curve Cryptography (ECC): Uses a curve diagram to represent points that solve a mathematical equation. ECC is faster and stronger than RSA. 

Diffie-Hellman: A key exchange technique that allows two users to securely exchange public and private keys over an insecure network. 

Digital Signature Standard (DSS): Incorporates the Digital Signature Algorithm (DSA). 

***

### Hash Functions

Hashing is a process by which a unique fixed-size identifier, often called a hash, is generated from data of arbitrary size. Hash functions are mathematical algorithms that produce a hash code or digest by processing the data. The primary attribute of a hash function is that it is a one-way function—data processed through a hash function is practically impossible to reverse-engineer.

![image](https://github.com/user-attachments/assets/0bd4ef6e-54dc-4c12-8f8b-57babb47b077)

### Properties of Hash Functions

Hash functions exhibit several crucial properties that ensure they are effective and secure for use in cryptography:

• Deterministic: The same input always produces the same output.

• Quick Computation: Hashes are computed quickly, making processes efficient even with large data volumes.

• Pre-image Resistance: It should be computationally infeasible to reverse the hash, meaning you cannot determine the original input from the hash output.

• Small Changes in Input Produce Big Changes in Output: Even a minor change in input (like changing one letter) should result in a completely different hash.

• Collision Resistance: It should be highly unlikely that two different inputs will produce the same hash output.


***

![image](https://github.com/user-attachments/assets/54df9585-bf1e-4cd6-ac45-e85cd2451a86)


***

## Uses

Cryptography is used for a variety of purposes in cybersecurity, such as

Data encryption: protecting data on databases (you wouldn't want SSN's stored in cleartext)

Secure communications (to both authenticate who sent a message, and if the message itself was altered)

Authentication (making sure that the intended person is receiving data)

Data integrity (hashing files to make sure that the information sent is accurate)
