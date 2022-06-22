# Packages

For this project we are using multiple packages for encryption and decryption used by the KeyUtils class in the libs folder which again is used by the front-end angular project and the back-end node API server. There are many outdated, incomplete or depricated packages for RSA encryption/decryption or packages who don't suport encryption by private key and decryption with the public key.

The packages we decided to use:
* node-rsa 
* sha1
* uuid

## node-rsa
We decided to use node-rsa as our main packages for encryption and decryption. This package is perfect for us to use in the monorepo because we use the same methods for encryption and decryption. We can easily create our Public and Private keys in the PKCS8 encryption scheme and encode it in base64 to send to our java android app. To make sure we can use a Node package in angular we had to add some properties in the polyfil.ts and in the tscongig.json cause it's a package mainly made to be used in a nodejs stack.

## sha1
To make sure that our encrypted requests and responses are integer, we hash the object in sha1 and send the hash with an uuid. This together will be encrypted by the private key and decrypted by the public key to secure authenticity. When we decode this package we can check if integrity is guaranteed by comparing the decrypted hash with the hash of the object.

## uuid
To make sure that we aren't vulnarable for a replay attack we have to send a random generated unique string with the packages we use a UUID that we encrypt together with the object hash. After decrypting we can store the UUID in the database or localstorage in the front-end and check if we already got a request or response with the same UUID. If it's the same we know we are being attacked by a replay attack and deny login or make sure the request returns an error.