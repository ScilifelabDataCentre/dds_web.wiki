# Framework: Flask

**Date:** 2019 / 2020

In the beginning of development the Python web framework Tornado was used, mainly due to it being used within other applications developed by the SciLifeLab Data Centre. However, it was later investigated whether Tornado was the best choice of framework for the Data Delivery System. The final choice was between Tornado and the microframework Flask. 

## Pros

|  Flask                                                     | Tornado                                                       |
|------------------------------------------------------------|---------------------------------------------------------------|
| Plenty of online resources                                 | Asynchronous - can handle thousands of concurrent connections |
| Flexible                                                   | Flexible                                                      |
| Simple                                                     | Fast                                                          |
| REST Support via extensions                                | Simple                                                        |
| Integrated testing system - improved stability and quality | Built-in support for user authentication                      |

## Cons

|  Flask                                                      | Tornado                                                       |
|-------------------------------------------------------------|---------------------------------------------------------------|
| No built-in support for user authentication (-> extensions) | Not as many online resources                                  |
| Efficiency can be affected by extensions                    | No built-in support for REST API                              |

Since Flask is flexible and simple, extensions provide a large variety of functionalities including REST API support, it has an integrated testing system and there is more online support than for Tornado, Flask was chosen as the better option for the Data Delivery System framework. The built-in asynchronicity in Tornado is not an important feature since the system will not be used by thousands of users at a given time.

Ref: [Python’s Frameworks Comparison: Django, Pyramid, Flask, Sanic, Tornado, BottlePy and More](https://www.netguru.com/blog/python-frameworks-comparison )

***

# Database: Relational - MariaDB

**Date:** 2020

The initial database used in the beginning of the development was the non-relational CouchDB. Later it was investigated whether this was the best approach or whether a relational database was better for the systems purposes. 

A relational database was eventually chosen for the Data Delivery System. The main motivation behind this is that we are forced to keep it structured and that it, when used in the correct way, can be more efficient than a non-relational database. Also, the security and data integrity are important aspects. MariaDB was chosen (rather than e.g. MySQL) as the relational database because of it’s query performance and that it provides many useful features not available in other relational databases.

Ref: [SQL vs NoSQL Exact Difference](https://www.softwaretestinghelp.com/sql-vs-nosql/)

***

# Password Authentication: Argon2id

**Date:** 2021

Since the Data Delivery System is aimed at handing large amounts of sensitive information, it’s important that the access to the system is controlled and validated in a secure manner. Simply hashing the passwords and saving the results is certainly not enough to guarantee this level of security, nor is salting the passwords before hashing. To handle the user accounts passwords, the algorithms `Scrypt` , `Bcrypt`  and `Argon2`  were discussed. These also include steps such as salting etc., however, they include additional steps, making them more resistant to multiple types of attacks, and are considered to be secure key derivation functions.

In the Alpha Version of the Data Delivery System, `Scrypt` was used via the Python `cryptography` package. The change has now been made to `Argon2`. Both `Scrypt` and `Argon2` are cryptographically secure KDFs, however `Argon2` is generally recommended over `Scrypt` since it's ASIC (specialized hardware) resistant and GPU (graphics cards) resistant, and has a better password cracking resistance than the other KDFs for similar configuration parameters for CPU and RAM usage. [KDF Info](https://wizardforcel.gitbooks.io/practical-cryptography-for-developers-book/content/mac-and-key-derivation/modern-key-derivation-functions.html)

Ref:
* [Scrypt - Practical Cryptography for Developers](https://wizardforcel.gitbooks.io/practical-cryptography-for-developers-book/content/mac-and-key-derivation/scrypt.html)
* [Bcrypt - Practical Cryptography for Developers](https://wizardforcel.gitbooks.io/practical-cryptography-for-developers-book/content/mac-and-key-derivation/bcrypt.html)
* [Argon2 - Practical Cryptography for Developers](https://wizardforcel.gitbooks.io/practical-cryptography-for-developers-book/content/mac-and-key-derivation/argon2.html)

***

# Compression check: Zstandard

**Date:** 2020

Gzip (GNU zip ) is one of the most popular compression algorithms and is suitable for compression of data streams, is supported by all browsers and comes as a standard in all major web servers. However, while gzip provides a good compression ratio , it is very slow compared to other algorithms. Since there is a variety of different compression algorithms it became unreasonable to test every alternative. Instead, prior knowledge about the algorithm Zstandard  lead to the choice of comparing gzip with Zstandard. 

To test the usefulness of the two options, they were tested in the processing chain together with the chosen encryption algorithm. The encryption speed using ChaCha20-Poly1305 (in mentioned case tested on a 109 MB file) is around 600 MB/s , but when adding compression as a preceding step, the speed was less than 3 MB/s and the compression ratio 3,25. Since the delivery system will be dealing with huge files, it’s important that the processing is efficient, and therefore that the chosen algorithms are fast. Due to this, Zstandard was tested with the same chunk size, resulting in a speed of 119 MB/s and a compression ratio of 3,1. Since Zstandard gave approximately the same compression ratio in a fraction of the time, Zstandard was chosen as the algorithm to be implemented within the Data Delivery System. 

***

# Encryption location: Local

**Date:** 2020

The optimal way of delivering the data to the owners would be to perform encryption- and decryption in-transit, thereby decreasing the amount of memory required locally and possibly the total delivery time. However, there have been some difficulties finding a working solution for this, including that the crypt4gh Python package used in the beginning of the development did not support it. On further investigation and contact with Safespring, we learned:
* Server-side encryption (and server-side stored keys) is technically possible on Safespring S3 storage but Safespring has chosen to not activate that function. 
* Most of the S3- and Boto clients that Safespring uses, e.g. the bash cli s3cmd, goes through GPG  which performs the encryption before uploading the files. GPG/PGP makes it possible to encrypt using one key and decrypt using one or more other keys. This enables a more automated process but does not simplify for us or contribute with anything useful to the delivery system. 
* All users of the Safespring backup service perform encryption on their own and handle the keys themselves. 

Due to this, encryption is performed locally before upload to the S3 storage. 

*** 

# Encryption algorithm: ChaCha20-Poly1305

**Date:** 2020

In the KTH SciLifeLab Use Case report it was stated that encryption within the Data Delivery System would be performed with the crypt4gh tool, the current cryptographic standard for genomics and health developed by the Global Alliance for Genomics and Health (GA4GH).  Although there are many advantages of using this file format, there are a number of different disadvantages:
* Does not protect against insertions, deletions or reordering. The MACs represent a block each, not the entire file [20]. 
* Does not provide any way of authenticating the files – the sending and receiving parties identities cannot be proven. The reader cannot know who has encrypted and sent the file, and the writer cannot know who decrypts and reads the file. 
* Although the possibility of file access by multiple users and random access is useful in many cases, for delivery purposes these features are not important and do not help.
* For encryption to begin, all previous operations such as compression, need to be finished. This means that the files need to be processed from start to end multiple times, leading to a large increase in delivery time. This will be specially evident for large or even huge files, which will be common in the delivery system. 
* It may have been possible to alter the crypt4gh package code to enable streaming (tested without success), however the file format does not provide simplifying properties for our purposes

Ref:
* [Crypt4GH: A secure method for sharing human genetic data](https://www.ga4gh.org/news/crypt4gh-a-secure-method-for-sharing-human-genetic-data/)
* [Crypt4GH utility — GA4GH cryptor](https://crypt4gh.readthedocs.io/en/latest/ )

When attempting to solve the different problems, switching to one of the algorithms AES-256-GCM or ChaCha20-Poly1305 was discussed. AES (the Advanced Encryption Standard), is a block cipher which combines the core algorithm with a mode of operation – techniques on how to process sequences of data blocks. In this case the mode is the Galois Counter Mode (GCM), and authenticated Encryption with Associated Data (AEAD) mode. One of the biggest advantages of using AES-256-GCM is that it is the most widely used (and therefore highly trusted) authenticated cipher, however some hurdles come with using it:
* Nonce repetition reduces the security drastically – tags can be forged [22]
* Not as fast in software implementations 
* Easy to get wrong
* Vulnerable to cache-timing attacks

Ref: 
* [Using AES-CCM and AES-GCM Authenticated Encryption in the Cryptographic Message Syntax (CMS)](https://tools.ietf.org/html/rfc5084)
* S. J. Nielson and C. K. Monson, Practical Cryptography in Python. 2019

ChaCha20-Poly1305 is a stream cipher and is the algorithm used within the crypt4gh tool. ChaCha20-Poly1305 is also (in addition to AES-GCM) an AEAD algorithm, and combines the encryption algorithm ChaCha20 with the authentication algorithm Poly1305. The advantages and disadvantages of using ChaCha20-Poly1305 for encryption in the Data Delivery System is listed below.
**Advantages**
* Is based on the ARX design – does not use substitution boxes as AES does and therefore does not produce cache footprints. It is therefore not vulnerable to cache-timing attacks. 
* Fast in software implementations. Multiple times faster than AES. 
* The security is currently considered to be at least as secure as AES-GCM
* Intrinsically simpler than AES
* Easier to implement and not as easy to get wrong 
* Used in Crypt4GH file format – the encryption format standard for genomics and health related data
* Part of the Internet Engineering Task Force (IETF) for secure network protocols IPSec, SSH, TLS

**Disadvantages**
* Not the general standard
* Has not undergone as much cryptanalysis as AES and may therefore be vulnerable to attacks which are currently unknown 
* May not be available for encryption of files uploaded via the web interface. T

During these comparisons we found that the advantages of ChaCha20-Poly1305 overweighed the advantages of using AES-256-GCM. Since files delivered within the system can be huge, it is important to choose a format or algorithm which has a high message size limit, is as fast and secure as possible for all file sizes, and has the least possible risk of implementation error. ChaCha20 fulfills this, and is in addition supported by both the Global Alliance for Genomics and Health, and IETF secure network protocols. Although ChaCha20 is not the general encryption standard, it is becoming increasingly more used, becoming favored over AES in certain aspects and so far cryptanalysis have not (to our knowledge) found any vulnerabilities that are deal-breakers. The ”issue” regarding client-side encryption in the browser for the web interface may not be an issue since client-side encryption in browsers are generally not recommended. In addition, it is not decided whether or not the files uploaded via the web interface will be encrypted or if the users attempting this will be directed to the CLI when handling any type of sensitive data. These points are still under investigation and discussion. However, if encryption in the browser would be decided, this could be solved in one of the following ways: 
* HTTPS will be used, which is secured via TLS. If TLS is deemed to give enough protection to the uploaded data from the browser to the server, ChaCha20 encrypts the files once they have reached the server and uploads them to Safespring S3 in a similar way as the CLI. 
* If an extra layer of security is needed, encryption can be performed in the browser using AES-GCM. Information on the algorithm used per specific file will be added to the database. 

Due to this, ChaCha20-Poly1305 was chosen as the encryption algorithm within the Data Delivery System. The algorithm description does not include how the data encryption key will be distributed in a secure manner – this will be handled in a similar way to the Crypt4GH format, but the public keys will be uploaded to the database and not saved within the files.

Ref: [ChaCha20 and Poly1305 for IETF Protocols](https://tools.ietf.org/html/rfc7539)

***

# Size of file chunks: 64 KiB

**Date:** 2020

Compression and encryption is performed in a streamed manner to avoid reading large files completely in memory. This is performed by reading the file in chunks, and the size of the chunks affect the speed of the algorithms, their memory usage, and the final size of the compressed and encrypted files. 

To find the optimal chunk size, a 33 GB file was compressed and encrypted using the chosen algorithms (Zstandard and ChaCha20-Poly1305) after reading the file in different sized chunks ranging from 4 KiB to 500 KiB. 64 KiB was chosen since the memory required for the operations increases after 64 KiB, without any significant gain in speed or compression ratio.

![2020-06-10_17-009_33GB_zstandard-level4_chacha20poly1305](https://user-images.githubusercontent.com/35953392/161818221-2b105fbf-c507-4c87-8783-318ed5b76edb.png)

_Compression ratio is defined as the uncompressed size divided by the compressed size, however, in this case the overhead of the encryption algorithm is also included. Thus here the compression ratio is calculated as the uncompressed size divided by the final size (compressed and encrypted)._

***

# File Integrity Guarantee: Nonce Incrementation and verification after download

**Date:** 2020

The Crypt4GH format encrypts the files in blocks of 64 KiB, after which each data blocks unique nonce, ciphertext and MAC are saved to the c4gh file. This guarantees the integrity of the data blocks, however it does not guarantee the integrity of the entire file, and it is therefore possible that some blocks are rearranged, duplicated or missing, without the recipient knowing. Although we have chosen to not use the Crypt4GH format within the delivery system, we do use the same cipher (ChaCha20-Poly1305) and (since we cannot read huge files in memory) we have chosen to read the files in equally sized chunks. Therefore the integrity issue can potentially give problems for the delivery system.

As described in the following sections, the file integrity checks performed within the Data Delivery System are: 
* Automatically using Boto3 as described above
* A file checksum generated by Zstandard and stored in the compressed file
* By using nonce incrementation during the encryption process
* The MACs generated during encryption and verified during decryption

## File integrity check after upload and download
Initially, a file md5 checksum was generated during file processing. After upload, the checksum was compared to the ETag for the S3 object, indicating if the complete files had been uploaded. However, this method did not work for multipart uploads - files larger than 5 MB. On investigation of this, an GitHub issue was found, which addresses the issue: 

> ”[…] the md5 is only equal to the ETag under certain circumstances (i.e. non multipart upload).
Boto3 does not integrity check the md5 of the entire file for multipart uploads, but it does send an md5 header for each part that is uploaded when doing a multipart upload such that if there is an md5 mismatch in any of the parts, it will retry the request until it is correct.
That is probably the best we can do while still doing the transfer efficiently because determining the MD5 and doing integrity checking would require streaming the entire file upfront into memory.” ([link to issue]( https://github.com/boto/boto3/issues/845#issuecomment-253924586))
 
Due to this, no checksum verification is used during the upload. However, the file integrity is checked by the Data Delivery System in other ways, as described below.

## File integrity guarantee via compression/decompression
The Python Zstandard package used in the Data Delivery System allows the user to specify write_checksum = True which results in a checksum of the compressed data being saved in the compressed file. We have not yet determined the exact process of this (e.g. if it updates the checksum for each chunk resulting in one for the entire file or if it saves each chunks checksum), however this is under investigation. None the less, this (at the least) provides an integrity assurance of the 64 KiB chunks, since decompression will fail if the checksums do not match. This protects the data recipient from any corrupted (and possibly harmful) files. However, files which are already in a compressed format will not be compressed by the Data Delivery System. 

## File integrity guarantee via encryption/decryption
One solution to the integrity guarantee issue is to generate an additional checksum, representing the entire file, but for security reasons it is recommended to let the checksum generation be handled by (and in connection to) the encryption algorithm. Another solution is to generate a random nonce, and increment it for each block [25]. In this case the decryption only needs to know the first blocks nonce, and then increments it in the same way as the encryption until the end of the file. If the decryption of a block fails - the file has been altered. 

Since the nonces are regarded as public knowledge, the incrementation of the nonces do not decrease security - it may on the other hand increase the security: unique nonces for each data block is vital to the cryptographic security and generating a random nonce for each data block increases the risk of nonce reuse. Incrementing the nonces however mean that 2^96 (for 96 bit nonces as used in ChaCha20-Poly1305) data blocks can be encrypted before nonce reuse – 2^96×64×1024×8≈5.2 ×10^21  terrabytes (TB). This number may even be higher, since ChaCha20 itself adds and increments 4 bytes to the user-specified nonce. None the less, it’s safe to say that files of this size will not exist. An extra advantage to the nonce incrementation option is that only the first nonce needs to be saved, reducing the encryption overhead by 128 bits per data block. 

One problem with this solution is that, although we guarantee the order of the data blocks, we don’t know if all the data blocks are present – blocks at the end of the file may be missing without us knowing. Due to this, we also save the last nonce to the file. If decryption reaches the last nonce, the files integrity is proven, if not – something has gone wrong. 

Finally, as stated in the introduction of this section, the ChaCha20-Poly1305 (more specifically the Poly1305 authenticator) algorithm produces a message authentication code (MAC) during encryption of each chunk. This MAC is automatically saved to the file together with the ciphertext . When decryption is performed, each MAC is automatically authenticated by the Poly1305 prior to the decryption process. Thus, if a MAC validation fails (the file chunk is corrupted or the key is not correct), decryption is not performed. This process thereby provides confidentiality of the data, confirms its integrity and provides a guarantee for the data recipient that it is not exposed to any corrupted data.

Ref: ["Encrypting a set of related messages"](https://libsodium.gitbook.io/doc/secret-key_cryptography/encrypted-messages)

## Checksum verification after download, decryption and decompression

**Date:** 2021

When processing the files, a checksum is automatically created representing the entire file, and saved in the database. During download, the user has the option of specifying the `--verify-checksum` option which verifies that the checksum generated after download, decryption and decompression is identical to the one saved in the database during upload. There is a small risk of hash collisions, however this risk is extremely small, specially with the checks explained above.  

***

# User Roles: Super Admin, Unit Admin, Unit Personnel, Researcher (incl. Project Owner)

**Date:** 2021-09-14

## Super Admin (DC)

* Manage: Add, Remove, Edit
   * Unit (instances)
   * Users
 
## Unit Admin
* Unit Personnel Permissions
* Manage: Add, Add to project, Remove from project, Remove account, Change permissions
    * Unit Admin
    * Unit User

## Unit Personnel
* Project Owner Permissions
* Upload
* Delete

## Research Account
* Remove own account
* List
* Download

### Project Owner
* Research User Permissions
* Manage: Invite, Add to project, Remove from project, Remove account, Change permissions
    * Project Owners
    * Research Users
 
*** 

# Two Factor Authentication Default: HOTP via email

**Date:** 2021-12-01

Initially, TOTP was implemented as the Two Factor Authentication. Authentication apps such as Authy or Google Authenticator could be set up and used to identify a user. However, due to some technical difficulties for some users, it was decided that we need to allow 2FA via mail as a default. Therefore, we will use email 2FA (using HOTP) as a default. 2FA with authenticator apps (with TOTP) will be implemented at some point and the users will be able to choose which method they want to use.

*** 

# Action Logging: Structured Logging

**Date:** 2022-01-12

Structured logging should be implemented on the action logging first - the logging which saves when a user tries to perform a specific action e.g. upload/download/list/auth/rm etc.

The information required to be logged: username, action, result (failed/successful), time, project in which the action was attempted.
When the action logs have been fixed we will discuss whether or not this will be implemented in the general logging as well, such as debugging and general system info.

Example: ["Structured Logging"](https://newrelic.com/blog/how-to-relic/python-structured-logging)

*** 

# Requirements Versions: Not pinned

**Date:** 2022-03-01

We will not pin the requirement versions. If at some point something stops working we will look into it then and update the requirements then. This will simplify the installation for the users which is one of our priorities.

***

# `--username` option: Remove

**Date:** 2022-03-02

Previously there was a --username option for all commands where the user could specify the username. It was decided to remove this. When using dds auth login command, either the existing encrypted token will be used or the user will be prompted to fill in the username and password.

***