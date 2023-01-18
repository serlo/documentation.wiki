**This page is still a work in progress and content is incomplete!**

This wiki page provides documentation for the integration of the serlo editor on the Edusharing platform. [Project repository](https://github.com/serlo/ece-as-a-service)

Edusharing is a learning platform in Rheinland-Pfalz. The platforms offers a folder & file structure to organize learning content. 

# Usage perspective

The following user stories describe how the editor will be integrated into Edusharing: A user on the platform Edusharing can create a new file or modify an existing one and select the serlo editor for editing. This will launch the serlo editor in a new browser tab and display the content. There, the user can modify the content using features provided by the editor such as rich text editing. Within the editor, the user can also embed other resources from edusharing like for example an image. 

# Technical perspective

When a user on the platform Edusharing opens a file using the editor, Edusharing will launch the editor as an LTI tool. 

When embedding content coming from the edusharing plaform inside the editor, the edior will launch Edusharing as an LTI tool using a Deep Linking flow. 

## Sequence diagram of Deep Linking LTI flow (Platform: Editor, Tool: Edusharing)

Follows closely the LTI specification, see: https://www.imsglobal.org/spec/security/v1p0/#openid_connect_launch_flow, see: https://www.imsglobal.org/spec/lti-dl/v2p0

Before this exchange, the editor was already successfully launched as an LTI tool by Edusharing and the user is currently inside the editor. 

```mermaid
%%{init: { "sequence": { "wrap": true, "width":300 } } }%%
sequenceDiagram
    participant Edusharing as Edusharing Server
    participant Browser as Editor plugin in browser
    participant Editor as Serlo Editor Server

    Note over Browser: Trigger: User clicks button "embed content from edusharing" in editor plugin frame. Then, an iframe is created and the following exchange happens within.
    Browser->>Editor: GET /lti/start-edusharing-deeplink-flow<br/>+ltik
    Note over Editor: Checks: <br/>Is dataToken set? <br/>Is ltik valid? (within lti.js) <br/>Creates session id (deeplinkFlowId) in database. 
    Editor->>Browser: "Login request" auto form<br/>+iss, +target_link_uri, +login_hint=editor,<br/> +client_id=editor, +lti_deployment_id=2, +lti_message_hint
    Note over Browser: Sets cookie: deeplinkFlowIdkeys
    Browser->>Edusharing: Form is automatically submitted<br/>GET {edusharing}/rest/lti/v13/oidc/login_initiations
    Note over Edusharing: Checks: <br/>Is iss allowed to launch the tool? <br/>Is target_link_uri the correct lti launch uri of this tool? <br/>Is client_id allowed to send a login request? 
    Edusharing->>Browser: "Authentication Request" auto form<br/>+nonce, +state, +lti_message_hint,<br/>+redirect_uri={edusharing}/rest/lti/v13/lti13, +client_id=editor<br/>
    Browser->>Editor: Form is automatically submitted<br/>GET /platform/login<br/>+cookie:deeplinkFlowId
    Note over Editor: Checks: <br/>Does login_hint match what was sent? <br/>Is this client_id and the redirect_uri in the allowed list? <br/>Is the deepllinkFlowId cookie matching an entry in the database? <br/>Creates id_token <br/>Updates database entry for this deeplinkFlowId with nonce and state values. 
    Editor->>Browser: "LTI deep link launch request" auto form<br/>+id_token, +state
    Browser->>Edusharing: Form is automatically submitted<br/>POST {edusharing}/rest/lti/v13/lti13
    Note over Edusharing: Checks: Does state match what was sent? <br/>Is id_token signature valid? <br/>Does nonce value in id_token match what was sent? <br/>Is user allowed to access resource? 
    Edusharing->>Editor: GET /platform/keys
    Editor->>Edusharing: Public keys to check it_token signature
    Edusharing->>Browser: "LTI deep link launch response" auto form<br/>+jwt, +state
    Browser->>Editor: Form is automatically submitted<br/>POST /platform/done<br/>+cookie:deeplinkFlowId
    Note over Editor: Checks: <br/>jwt param is present and valid? <br/>deeplinkFlowId can be found in database session info? <br/>State is valid? <br/>Delete deeplinkFlowId session in database
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/jwks
    Edusharing->>Editor: Public keys to check jwt
    Editor->>Browser: HTML containing script that sends repositoryId and nodeId to the parent of the iframe. 
    Note over Browser: Iframe is closed. Editor plugin frame for edusharing resource continues now. 
    Browser->>Editor: GET /lti/get-embed-html<br/>+nodeId, +repositoryId<br/>+Authorization: Bearer {ltik}, +cookie:deeplinkFlowId
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/details/serlo-edusharing/{nodeId}<br/>+displayMode=inline, jwt
    Edusharing->>Editor: HTML snippet
    Editor->>Browser: HTML snippet
    Note over Browser: HTML snipped is displayed within the editor plugin frame. 
```

- **ltik**: Created by the platform (edusharing) after successfully launching the editor as a LTI tool. Contains information like: Which user launched the tool? In what context (e.g. nodeId of the resource that was opened using the editor)? The ltik is an OpenID Connect token in the form of a JWT.

Example content: 
```json
{
  "platformUrl": "http://repository.127.0.0.1.nip.io:8100/edu-sharing",
  "clientId": "piQ0JV8O880ZrVt",
  "deploymentId": "1",
  "platformCode": "ltiaHR0cDovL3JlcG9zaXRvcnkuMTI3LjAuMC4xLm5pcC5pbzo4MTAwL2VkdS1zaGFyaW5ncGlRMEpWOE84ODBaclZ0MQ%3D%3D",
  "contextId": "http%3A%2F%2Frepository.127.0.0.1.nip.io%3A8100%2Fedu-sharingpiQ0JV8O880ZrVt1d882efaa-1f84-4a0f-9bc9-4f74f19f7576_604f62c1-6463-4206-a571-8c57097a54ae",
  "user": "admin",
  "s": "nflvshrb8204rn2m0h0q38r9x",
  "iat": 1673960798
}
```

- **iss**: Issuer. Who is requesting or who created a JWT.

- **iat**: Issued At Time. 

- **exp**: Expiry time. Token becomes invalid at that time. 

- **aud**: Audience. Who are the recipients of this token. 

- **sub**: Subject in LTI. User id. 

- **login_hint**: Unique identifier created by the editor server. Should come back unmodified when receiving an Authentication Request. 

- **target_link_uri**: Final tool uri for the LTI launch. For edusharing: .../edu-sharing/rest/lti/v13/lti13

- **dataToken**: Supplied by edusharing during the lti launch of the editor. Sent back to Edusharing in some interactions. Used by edusharing to check for correct sender of messages. Does not have to be processed in any way outside of Edusharing, just send it back when edusharing expects it. 

- **nodeId**: Id of a file in edusharing. During the launch of the serlo editor the nodeId is the file that was opened in edusharing with the editor. Example: 604f62c1-6463-4206-a571-8c57097a54ae. When embedding content from edusharing in the editor, the nodeId will be the id of the file that you embed. Example: 960c48d0-5e01-45ca-aaf6-d648269f0db2

- **lti_message_hint**: A hint built from the triplet user, nodeID, dataToken. Checked during /platform/login.

- **deeplinkFlowId**: Cookie set in the browser that refers to a session on the editor server during the deep linking flow.

- **lti_deployment_id**: 

- **nonce**: Value that uniquely identifies this Authentication Request. Coming from the tool server. Needs to be included in the id_token in the response to the Authentication Request. 
See: https://www.imsglobal.org/spec/security/v1p0/#step-2-authentication-request

- **state**: Used to maintain state between request and callback on the Edusharing server.
See: https://openid.net/specs/openid-connect-core-1_0.html

- **id_token**: JWT that contains information about user, context, ... under which the tool should be launched. Also specifies that this is a deep linking request. 

Example content:
```json
{
  "iss": "http://localhost:3000/",
  "aud": "editor",
  "sub": "admin",
  "nonce": "nonce-value",
  "dataToken": "kOXGc6AbqYW7iHOl3b48Pj/ngudoLCZk+DJwYxAg9wTiKsN9TKRY13qU+6vNNMEV2Guya3NPWO+Ay8IJDtQWMKxnkku/3mc+n64TIgMjs2yY7wXMYcvoRK4C9iXXpydNWQCGreYU2BcnMwne/b5BngOvBjqqVCPLMGT/lmvylP//GCzM7V99h9fKVMrgY97qOdsB1O0Ti//E3odWU1dFUMu3NLPy3MdTHXdViQpyPFRpgnZ8kcywDl0bLYSKy0pUuJy0hBvlnGmFyKlcQ38HaR2CZ9wRxrNgRxxEzGd8J+T6YSNoD8OyB9Nyjbp0N3tog4XhEZ/UASIqLYBzk+ygOA==",
  "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "2",
  "https://purl.imsglobal.org/spec/lti/claim/message_type": "LtiDeepLinkingRequest",
  "https://purl.imsglobal.org/spec/lti/claim/version": "1.3.0",
  "https://purl.imsglobal.org/spec/lti/claim/roles": [],
  "https://purl.imsglobal.org/spec/lti/claim/context": {
    "id": "604f62c1-6463-4206-a571-8c57097a54ae"
  },
  "https://purl.imsglobal.org/spec/lti-dl/claim/deep_linking_settings": {
    "accept_types": [
      "ltiResourceLink"
    ],
    "accept_presentation_document_targets": [
      "iframe"
    ],
    "accept_multiple": true,
    "auto_create": false,
    "deep_link_return_url": "http://localhost:3000/platform/done",
    "title": "",
    "text": ""
  },
  "iat": 1673960805,
  "exp": 1673960865
}
```
- **jwt**: JWT coming from edusharing that contains the deep linking response.

Content example: 
```json
{
  "iss": "editor",
  "aud": "http://localhost:3000/",
  "nonce": "nonce-value",
  "azp": "http://localhost:3000/",
  "https://purl.imsglobal.org/spec/lti/claim/deployment_id": "2",
  "https://purl.imsglobal.org/spec/lti/claim/message_type": "LtiDeepLinkingResponse",
  "https://purl.imsglobal.org/spec/lti/claim/version": "1.3.0",
  "https://purl.imsglobal.org/spec/lti-dl/claim/content_items": [
    {
      "custom": {
        "repositoryId": "serlo-edusharing",
        "nodeId": "960c48d0-5e01-45ca-aaf6-d648269f0db2"
      },
      "icon": {
        "width": "null",
        "url": "http://repository.127.0.0.1.nip.io:8100/edu-sharing/themes/default/images/common/mime-types/svg/file-image.svg",
        "height": "null"
      },
      "type": "ltiResourceLink",
      "title": "2020-11-13-152700_392x305_scrot.png",
      "url": "http://repository.127.0.0.1.nip.io:8100/edu-sharing/rest/lti/v13/lti13/960c48d0-5e01-45ca-aaf6-d648269f0db2"
    }
  ],
  "iat": 1673960805,
  "exp": 1673960865
}
```