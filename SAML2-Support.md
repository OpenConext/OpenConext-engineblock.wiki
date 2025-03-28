The OpenConext Engine supports the following:

## Bindings
While we prefer HTTP-Redirect for AuthnRequests and HTTP-POST for Response messages, the Engine doesn't differentiate between types of messages. All bindings can be used with all message types.

Supported:
- HTTP-POST
- HTTP-Redirect

Unsupported:
- ~~SOAP~~
- ~~POAS~~
- ~~HTTP-Artiface~~
- ~~URI~~

## Messages
Supported:
- [[AuthnRequest|SAML2 AuthnRequest Processing]]
- [[Response|SAML2 Response Processing]]
- [[XML Digital Signature Support]]
- [[XML Encryption Support]]

Unsupported:
- ~~AssertionIDRequest~~
- ~~ArtifactResolve~~
- ~~ArtifactResponse~~
- ~~ManageNameIDRequest~~
- ~~ManageNameIDResponse~~
- ~~LogoutRequest~~
- ~~LogoutResponse~~
- ~~NameIDMappingRequest~~
- ~~NameIDMappingResponse~~
 
## Compliance
Engine is [[SAML2Int|https://kantarainitiative.github.io/SAMLprofiles/saml2int.html]] compliant.

## Other
Supported SAML2 features:
- Discovery (or "Where Are You From") screen to allow a user to select his / her Identity Provider
- Signature validation on SAML Request and Response
- User Consent

Noted features Engine does NOT support:
- ~~Seeding the proxy through Unsollicited Responses~~
- ~~Single Log Out~~

> [[Why Single Log Out Doesn't Work|https://wiki.shibboleth.net/confluence/display/SHIB2/SLOIssues]]