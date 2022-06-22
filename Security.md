## Security in the backend
### Keys generated in the backend

### Handling with requests and responses
#### Encrypting
When sending a request a generated id is attached next to the object that will be in the request. <br />
These two are hashed. <br />
The hash of these two items is then encrypted via the privateKey of the user.  <br />
(This could also be the backend server, when sending something back) <br />
This is the signature and will be placed together with the plain object in the request. <br />
![](https://github.com/Pjiwm/circle-project/blob/dev/doc-diagrams/requests.jpg)

#### Decrypting
A request should also be broken down later to check its integrity and do something with its content. <br />
To validate a request and proceed further the first step is to decrypt with the public key. These keys are stored on the database of the backend web server. <br />
Now there's access to the generated uuid and the hashed Object. <br />
The plain Object in the request can be hashed and compared. If these line up the object has not been tempered with. <br />
There still might be a replay attack. This is what the generated uuid is for. Every uuid that has been used once is stored in the database on the web server. If the uuid exists in the database this request has already been done, hence it being a replay attack. <br />
If the hashes are equal and the uuid does not exist in the database yet an OK response can be send back. <br />
Obviously the web server also encrypts its response in the same manner as seen in the prior image using the privateKey of the web server. <br />
![](https://raw.githubusercontent.com/Pjiwm/circle-project/dev/doc-diagrams/response.jpg)

## Flow of the frontends

### Application flow in the android app
A private key is given to the user beforehand.

![](https://raw.githubusercontent.com/Pjiwm/circle-project/main/doc-diagrams/SecurityFlowCircle.png)

### Application flow in the TruYou Angular web app
During the fill form process a private key will be inserted. This is where the user logs in. <br />
In the center of the diagram `KeyUtils` is referenced. This is a library in the monorepo. The same utils can be used in both front and back end. This helps with encryption and decryption consitency.

![](https://raw.githubusercontent.com/Pjiwm/circle-project/main/doc-diagrams/sequence%20diagram.jpeg)