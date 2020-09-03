# openssl.conf
```
[ req ]
default_md = sha512
default_bits = 4096
default_days = 730
distinguished_name = req_distinguished_name
req_extensions = v3_req

[ req_distinguished_name ]
countryName = Country
countryName_default = IT
countryName_min = 2
countryName_max = 2
localityName = Locality Name (eg, city)
localityName_default = Rome
stateOrProvinceName = State or Province Name (full name)
stateOrProvinceName_default = Italy
organizationName = Organization
organizationName_default = MyOrganization
organizationalUnitName = Organizational Unit Name (eg, section)
organizationalUnitName_default = MyOU
commonName = Common Name
commonName_default = RSSMRA30A01H501I/7048050620289481.2lDFID4GIxCymhmk1WsFJEXhH+M=
commonName_max = 64
emailAddress = Email Address
emailAddress_default = mario.rossi@test.local
emailAddress_max = 100
givenName = Given Name
givenName_default = MARIO
givenName_max = 100
surname = Surname
surname_default = ROSSI
surname_max = 100
dnQualifier = DN Qualifier
dnQualifier_default = 2020210253A1857
dnQualifier_max = 100
serialNumber = Serial Number
serialNumber_default = RSSMRA30A01H501I
serialnumber_max = 100

[ certauth ]
subjectKeyIdentifier = hash
authorityKeyIdentifier = keyid:always,issuer:always
basicConstraints = CA:true

[ server ]
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
nsCertType = server

[ v3_req ]
extendedKeyUsage = serverAuth, clientAuth, codeSigning, emailProtection
basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
nsCertType = client

[ client ]
basicConstraints = CA:FALSE
keyUsage = digitalSignature, keyEncipherment, dataEncipherment
extendedKeyUsage = clientAuth
nsCertType = client
subjectAltName=email
```

# cns.ext
```
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
certificatePolicies=@cns

[ cns ]
policyIdentifier = 1.3.76.16.2.1
CPS.1 = http://www.cnipa.gov.it
userNotice.1 = @cns_notice

[ cns_notice ]
explicitText = "Identifies X.509 authentication certificates issued for the italian National Service Card (CNS) project in according to the italian regulation"
```

# CA 
```
openssl req -newkey rsa:4096 -keyform PEM -keyout ca.key -x509 -days 3650 -outform PEM -out ca.cer
```

# Server
```
openssl genrsa -out server.key 4096
openssl req -new -key server.key -out server.req -sha256
openssl x509 -req -in server.req -CA ca.cer -CAkey ca.key -set_serial 100 -extensions server -days 1460 -outform PEM -out server.cer -sha256
rm server.req
```

# Client
```
openssl genrsa -out client.key 4096
openssl req -config openssl.conf -new -key client.key -out client.req
openssl x509 -req -in client.req -CA ca.cer -CAkey ca.key -set_serial 101 -extfile cns.ext -days 365 -outform PEM -out client.cer
openssl x509 -text -noout -in client.cer
# openssl pkcs12 -export -inkey client.key -in client.cer -out client.p12
```