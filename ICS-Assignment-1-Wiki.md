Welcome to the SPPU-Semester7-CL7_LAB wiki!

***

### Assignment 1 :- Write a program in C++ or Java to implement RSA algorithm for key generation and cipher verification
## Asymmetric/Public Key Algorithm
* Public key algorithms were evolved to solve the problem of key distribution in symmetric algorithms. This is achieved by using one key for encryption and a different but related key for decryption. 
* These algorithms are designed such that it is computationally infeasible to determine the decryption key given only knowledge of the cryptographic algorithm and the encryption key. 
* Also in some algorithms, such as RSA, either of the two related keys can be used for encryption, with the other used for decryption.

***


* Each user generates a pair of keys to be used for the encryption and decryption of messages.
* Each user places one of the two keys in a public register or the other accessible file. This is the public key. The companion key is kept private. Each user maintains a collection of public keys obtained from other parties participating in communication.
* If A wishes to send a confidential message to B, A encrypts the message using B’s public key.
* When B receives the message, B decrypts it using B’s private key. No other recipient can decrypt the message because only B knows B’s private key.

***

## RSA Algorithm
* RSA (which stands for Rivest, Shamir and Adleman who first publicly described it), an algorithm for public-key cryptography involves three steps key generation, encryption and decryption.
* RSA is a block cipher with each block having a binary value less than some number n. That is the block size must be less than or equal to log2 (n). Encryption &decryption are of the following form, for some plaintext block M and ciphertext block C:
* C = M^e mod n
       M = C^d mod n = (Me) d mod n= M^ed mod n
* Both sender and receiver must know the value of n. The sender knows the value of e, and only the receiver knows the value of d. Thus, this is a public-key encryption algorithm with a public key of PU = {e, n} and a private key of PR = {d, n}. For this algorithm to be satisfactory for public key encryption, the following requirements must meet:
1. It is possible to find values of e, d, n such that Med = M mod n for all M<n.
2. It is relatively easy to calculate Me and Cd for all values of M<n.
3. It is infeasible to determine d given e and n. 

***


## Algorithm Key Generation
* The keys (public key and private key) for the RSA algorithm are generated as:
* Choose two distinct prime numbers p and q.
* For security purposes, the integers p and q should be chosen at random, and should be of similar bit-length. Prime integers can be efficiently found using a primality test.
* Compute n = pq.
* n is used as the modulus for both the public and private keys
* Compute φ(n) = (p – 1)(q – 1), where φ is Euler's totient function
* Choose an integer e such that 1 < e <φ (n) and gcd (e, φ (n)) = 1, i.e. e and φ (n) are co prime.
1. e is released as the public key exponent.
2. e having a short bit-length and small Hamming weight results in more efficient encryption - most commonly 0x10001 = 65537. However, small values of e (such as 3) have been shown to be less secure in some settings.
* Determine d = e–1 mod φ(n); i.e. d is the multiplicative inverse of e mod φ(n).
1. This is more clearly stated as solve for d given (d*e)mod φ(n) = 1
2. This is often computed using the extended Euclidean algorithm.
3. d is kept as the private key exponent.

***
## Algorithm for Encryption
* Alice transmits her public key (e, n) to Bob and keeps the private key secret. Bob then wishes to send message M to Alice. He computes the ciphertext c corresponding to C = M^e mod n
* This can be done quickly using the method of exponentiation by squaring. Bob then transmits C to Alice.
## Algorithm for Decryption
* Alice can recover M from C by using her private key exponent d via computing M = C^d mod n

***
## Example of RSA
* Select two prime numbers, p = 17 and q = 11.
* Calculate n = pq = 17*11 = 187.
* Calculate Ø(n) = (p-1)(q-1) = 16*10 = 160.
* Select ‘e’ such that relatively prime to Ø(n) = 160 and less than Ø(n); we choose e = 7.
* Determine d such that de ≡ 1 (mod 160) and d < 160. The correct value is d = 23, because 23*7 =161 = 10*16 + 1; d can be calculated using the extended Euclid’s algorithm





