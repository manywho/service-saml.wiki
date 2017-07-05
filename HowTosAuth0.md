> [Wiki](Home) ▸ **How Tos**

## How to Configure Auth0 to work with ManyWho SSO using SAML

### Create a new Client

* Set a name (e.g. my manywho auth app)
* choose Regular Web Applications
* click in create

Now is needed to configure settings, addons and connections.

#### Settings

These changes are needed:

* Token Endpoint Authentication Method to Basic
* Allowed Callback URLs https://staging.manywho.com/api/run/1/saml
* Activate Use Auth0 instead of the IdP to do Single Sign On
* in advanced settings download the certificate
* click in save

#### Addons

* select SAML2 Web APP
* from the tab settings. In Application Callback URL copy and paste this url https://staging.manywho.com/api/run/1/saml
* click save
* from the tab usage. copy  Identity Provider Login URL
* close

#### Connections

* select the connection that you want to use (to an easy start you can use Username-Password-Authentication, database )

That is all what you need to do in Auth0

### Create a new service at ManyWho

* Type a name (e.g. Auth0 SAML Service)
* paste in the url https://services-staging.manywho.com/api/saml/1
* click continue


in the **Login URL** past the "User access URL" (we have Identity Provider Login URL value already saved from an early step)
E.g. https://your_user.eu.auth0.com/samlp/diIaEInPnP37Sf123456

**Certificate** create a Encrypted value (leave it empty for now):

**Assertion Consumer Service (URL)** should be https://staging.manywho.com/api/run/1/saml

**Identifier of the IdP entity (URI)** should be what you have choosen at the Azure e.g. manywho.myapp.identifier

**Identifier of the SP entity (URI)** copy and paste http://localhost

**No XML Validation** should be false

**Debug** should be false (can be set to true if debug is needed, but it should be always false at production)

**Supported Users** leave it empty. In case you want to use this functionality, azure use the email to authenticate (e.g. username1,user@domain.com;username2,user2@domain.com)

**Supported Groups** leave it empty. In case you want to use this functionality remember to populate in azure the attribute http://schemas.microsoft.com/ws/2008/06/identity/claims/groups



### Modify the service

We need to do some modification using the ManyWho Api

1. find the service with this command GET api/draw/1/element/service?filter= and copy the id of the SAML service
2. execute GET api/draw/1/element/service/{id of the service} and copy the response
3. paste in the body the response from the last api call, but changing "sendDecryptedValues" to true and execute POST api/draw/1/element/service

Something similar, but this time with the certificate value

1. find the value with this command GET api/draw/1/element/value?filter= and copy the id of the Certificate value
2. execute GET api/draw/1/element/value/{id of the value} and copy the response
3. paste in the body the response from the last api call, but replace ``"__ENCRYPTED__"`` for the content of the row certificate and execute POST api/draw/1/element/value 

After this point you will be able to protect a flow using Auth0 with a SAML app.