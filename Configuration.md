> [Wiki](Home) ▸ **Configuration**

#### Configuration

When installing the Service, you should use the following settings:

**Connection Uri**

`https://services-staging.manywho.com/api/saml/1`


**Configuration Values**

Name | Type | Required | Description
---- | ---- | :------: | -----------
Certificate | Encrypted | ✔ | Certificate (it will be used to verify the signature of the saml assertion).
Login URL | String | ✔ | Url where the user will be redirected to do log in.
SAMLRequest| String | ✔ | samlp AuthnRequest.

Example of SAMLRequest

```xml
<samlp:AuthnRequest xmlns="urn:oasis:names:tc:SAML:2.0:metadata" ID="idmanywho" "Version="2.0" IssueInstant="CURRENT_TIMESTAMP" xmlns: samlp="urn:oasis:names:tc:SAML:2.0:protocol">
    <Issuer xmlns="urn:oasis:names:tc:SAML:2.0:assertion">https://flow.manywho.com/api/run/1/saml</Issuer> 
</samlp:AuthnRequest>
```

The CURRENT_TIMESTAMP will be translate to the current timestamp of the server.

** The SAML Id Provider **

It should provide an assertion with the follow claims:

* http://manywho.com/saml/emailaddress
* http://manywho.com/saml/firstname
* http://manywho.com/saml/lastname
