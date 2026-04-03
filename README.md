# df-mod4-tools

This project explores several digital forensics techniques including importing hash databases, identifying notable evidence, calculating partial hashes, and performing simple encryption/decryption.

## Exercise 1 – Import Known Hash Database
Imported NSRL hash database into Autopsy. This allows investigators to automatically filter out known system files and focus only on suspicious content. A screenshot is shown in ex1.

## Exercise 2 – Create Evidence Hash Database
Tagged Special Project-A files and created a hash database. This allows investigators to identify these files on other systems quickly. A screenshot is shown in ex2.

## Exercise 3 – Hex Editor Match File Remnants

Used ImHex to open a Word document and calculate its SHA256 hash. I then opened the Jefferson Quotes document and calculated the hash value for the first sector (512 bytes). This demonstrates how investigators can match file remnants left behind after deletion. When files are deleted, their data may still exist on disk until overwritten. Hashing partial data helps identify these remnants. A screenshot is shown in ex3.

## Exercise 4 – Simple Encryption
Used Vigenère encoding to hide evidence. Bit shifting and simple encryption can conceal data but investigators can reverse the process to recover evidence. A screenshot is shown in ex4.
