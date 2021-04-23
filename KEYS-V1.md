# KeystoreService
    Factory
## Configuration
    - Keystore Name
    - Keystore path
    - Boolean randomize password
## Java API
    - KeyStore getKeyStore()
    - Entry getEntry(alias)
    - void setEntry(alias, entry)
    - Map<String, Entry> getEntries()
    - void deleteEntry(alias)
    - List<KeyManager> getKeyManagers(algorithm)
    - void createKeyPair(alias, algorithm, keySize, signatureAlgorithm, attributes)
    - void createKeyPair(alias, algorithm, keySize, signatureAlgorithm, attributes, secureRandom)
    - String getCSR(keyPair, principal, signerAlg)
    - String getCSR(alias, principal, signerAlg)
    - List<String> getAliases()

# KEYS-V1
    Singleton
## MQTT/REST API
    - GET KEYS-V1/keystores    (/keystores)
        - Response: 
            - keystoreServicePid, size, type
    - GET KEYS-V1/keystores/entries     (/keystores/entries)
        - Response (trustedcertificate): 
            - keystoreServicePid, alias, type, subject, SAN, issuer, start date, expiration date
            - <full cert> 
        - Response (privateKey):
            - keystoreServicePid, alias, type, algorithm
            - privatekey, certificatechain
    - GET KEYS-V1/keystores/entries   (/keystores/entries?keystoreServicePid={keystoreServicePid}) 
        - Request (JSON Object)
          - keystoreServicePid
  
        - Response (certificate):
            - keystoreServicePid, alias, type, subject, SAN, issuer, start date, expiration date
            - <full cert> 
        - Response (privateKey): 
            - keystoreServicePid, alias, type, algorithm
            - <full cert chain>
    - GET KEYS-V1/keystores/entries   (/keystores/entries?alias={alias})
        - Request (JSON Object)
          - alias
        - Response (certificate):
            - keystoreServicePid, alias, type, subject, SAN, issuer, start date, expiration date
            - <full cert> 
        - Response (privateKey): 
            - keystoreServicePid, alias, type, algorithm
            - <full cert chain> 
    - GET KEYS-V1/keystores/entries/entry   (/keystores/entries/entry?keystoreServicePid={keystoreServicePid}&alias={alias}) 
        - Request (JSON Object)
          - keystoreServicePid
          - alias
        - Response (certificate):
            - keystoreServicePid, alias, type, subject, SAN, issuer, start date, expiration date
            - <full cert> 
        - Response (privateKey): 
            - keystoreServicePid, alias, type, algorithm
            - <full cert chain> 
    - POST KEYS-V1/keystores/entries/certificate    (/keystores/entries/certificate)  
        - Request (certificate):  (JSON Object)
            - keystoreServicePid, alias, certificate
        - Response:
            - 204
    - POST KEYS-V1/keystores/entries/keypair    (/keystores/entries/keypair)  
        - Request (keyPair):  (JSON Object)
            - keystoreServicePid, alias, algorithm, size, signatureAlgorithm, attributes
        - Response: 
            - 204
    - POST KEYS-V1/keystores/entries/csr   (/keystores/entries/csr)
        - Request (csr): (JSON Object)
            - keystoreServicePid, alias, signatureAlgorithm, attributes
        - Response: 
            - csr
    - DEL KEYS-V1/keystores/entries   (/keystores/entries)
        - Request: (JSON Object)
            - keystoreServicePid
            - alias
        - Response
            - 204