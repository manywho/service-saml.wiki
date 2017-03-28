> [Wiki](Home) ▸ **How Tos**

## How to Configure Azure AD to work with ManyWho SSO using SAML

### Create a SSO application inside Azure AD with support for SAML

### Copy the "User access URL" 
(e.g. https://myapps.microsoft.com/signin/Name_of_the_app/xxxxx)

### Create and download a raw certificate for that application

### Add ManyWho claims to the SAML assertion

in the Single sign-on section include this new claims (you need to check "View and edit all other user attributes")

* http://manywho.com/saml/emailaddress user.mail
* http://manywho.com/saml/firstname user.givenname
* http://manywho.com/saml/lastname user.surname
 
### Install the service

in the **Login URL** past the "User access URL"
in the **SAMLRequest** copy this request:

```xml
<samlp:AuthnRequest xmlns="urn:oasis:names:tc:SAML:2.0:metadata" ID="idmanywho" "Version="2.0" IssueInstant="CURRENT_TIMESTAMP" xmlns: samlp="urn:oasis:names:tc:SAML:2.0:protocol">
    <Issuer xmlns="urn:oasis:names:tc:SAML:2.0:assertion">https://flow.manywho.com/api/run/1/saml</Issuer> 
</samlp:AuthnRequest>
```

create an empty Value for the **Certificate**


### Modify the service

We need to do some modification using the ManyWho Api

1. find the service with this command GET api/draw/1/element/service?filter= and copy the id of the SAML service
2. execute GET api/draw/1/element/service/{id of the service} and copy the response
3. paste in the body the response from the last api call, but changing "sendDecryptedValues" to true and execute POST api/draw/1/element/service

Something similar, but this time with the certificate value

1. find the value with this command GET api/draw/1/element/value?filter= and copy the id of the Certificate value
2. execute GET api/draw/1/element/value/{id of the value} and copy the response
3. paste in the body the response from the last api call, but replace "__ENCRYPTED__" for the content of the row certificate and execute POST api/draw/1/element/value 

After this point you will be able to protect a flow using Azure AD with a SAML app.