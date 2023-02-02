This wiki page provides documentation for the integration of the Serlo Editor in the edu-sharing platform (Repository: https://github.com/serlo/ece-as-a-service). [Edu-sharing](https://edu-sharing.com/) is a learning platform which is for example deployed in the LMS of Rheinland-Pfalz. Edu-sharing offers a folder & file structure to organize and to index & search learning content. 

# Usage perspective of the Serlo Editor integration

The following user stories describe how the editor will be integrated into edu-sharing: A user on the platform can create a new file or modify an existing one and select the Serlo Editor for editing. This will launch the Serlo Editor in a new browser tab and display the content of the selected resource. There, the user can modify the content using features provided by the editor such as rich text editing. Within the editor, the user can also embed other resources from edu-sharing, like for example an image or H5p files. Finally the content can be saved and is stored on the edu-sharing platform. 

# Technical perspective of the Serlo Editor integration

When a user on edu-sharing opens a file using the editor, edu-sharing will launch the Serlo Editor as an LTI tool. edu-sharing acts as a LTI platform in this case. 

LTI is a standard that allows a learning platform and a learning tool to exchange data. See this short [introduction to LTI](https://www.youtube.com/playlist?list=PLb5mG7w3UZkPKHODmz5YCkIqnWQEsjMkd). 

When embedding content coming from the edu-sharing Platform inside the editor, the Serlo Editor will launch edu-sharing as an LTI tool using a LTI Deep Linking flow. That means, while the Serlo Editor was launched as a LTI Tool first, it now acts as a LTI Platform and launches edu-sharing as a LTI tool. 

## LTI launch messages

LTI specifies a series of messages that need to be exchanged in order to perform a LTI launch. These are not exchanged directly between the platform and tool server. Instead, the browser acts as middleman in the communication. That means, a series of messages will be sent back and forth within a browser tab or iframe using redirects or auto post forms. When this is finished, the browser tab or iframe will contain the requested resource from the tool. 

## LTI and JWT

Most messages in LTI are going through the browser. In order to verify the authenticity of a message, LTI uses JWT. Using the public key of the sender, the recipient of a message can verify the JWT signature. This ensures that the content originates from a trusted sender and was not tempered with.

## lti.js

[Lti.js](https://cvmcosta.me/ltijs/#/provider) handles the entire launch process of opening the Serlo Editor as a LTI tool. 

When the editor is successfully launched, lti.js will create a signed session cookie in the database and create a JWT called ltik. Both contain information about the platform and user id during the launch. 

Each following request going to endpoints '/lti' or '/lti/...' needs to supply the session cookie and the ltik for authentication. If authentication fails, the request will not be forwarded to the request handler. See: https://cvmcosta.me/ltijs/#/provider?id=request-authentication

## Sequence diagram of Deep Linking LTI flow (Platform: Editor, Tool: edu-sharing)

Before this exchange, the editor was already successfully launched as an LTI tool by edu-sharing and the user is currently inside the editor. 

This flow is initiated when a user wants to embed content from edu-sharing within the Serlo Editor. 

The implementation follows closely the LTI specification, see: https://www.imsglobal.org/spec/security/v1p0/#openid_connect_launch_flow, see: https://www.imsglobal.org/spec/lti-dl/v2p0

### Only Message Names

```mermaid
%%{init: { "sequence": { "wrap": true, "width":500 } } }%%
sequenceDiagram
    participant Edusharing as Edusharing Server
    participant Browser as Serlo Editor in Browser
    participant Editor as Serlo Editor Server

    Note over Browser: Trigger: User clicks button "embed content from edusharing" within a newly created Serlo Editor plugin. Then, an iframe is created and the following exchange happens within.
    Browser->>Editor: GET /lti/start-edusharing-deeplink-flow
    Editor->>Browser: "Login Request"
    Browser->>Edusharing: GET {edusharing}/rest/lti/v13/oidc/login_initiations
    Edusharing->>Browser: "Authentication Request"
    Browser->>Editor: GET /platform/login
    Editor->>Browser: "Authentication Response containing LTI Deep Linking Request"
    Browser->>Edusharing: POST {edusharing}/rest/lti/v13/lti13
    Edusharing->>Editor: GET /platform/keys
    Editor->>Edusharing: Public keys to check it_token signature
    Edusharing->>Browser: "LTI Deep Linking Response"
    Browser->>Editor: POST /platform/done
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/jwks
    Edusharing->>Editor: Public keys to check jwt
    Editor->>Browser: HTML containing script that sends repositoryId and nodeId to the parent of the iframe. 
    Note over Browser: Iframe is closed. Editor pGET {edusharing}/rest/lti/v13/oidc/login_initiationslugin frame for edusharing resource continues now. 
    Browser->>Editor: GET /lti/get-embed-html
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/details/serlo-edusharing/{nodeId}
    Edusharing->>Editor: HTML snippet
    Editor->>Browser: HTML snippet
    Note over Browser: HTML snipped is displayed within the editor plugin frame. 
```

### Detailed

```mermaid
%%{init: { "sequence": { "wrap": true, "width":500 } } }%%
sequenceDiagram
    participant Edusharing as Edusharing Server
    participant Browser as Serlo Editor in Browser
    participant Editor as Serlo Editor Server

    Note over Browser: Trigger: User clicks button "embed content from edusharing" within a newly created Serlo Editor plugin. Then, an iframe is created and the following exchange happens within.
    Browser->>Editor: GET /lti/start-edusharing-deeplink-flow<br/>+ltik +{cookies set by lti.js earlier}
    Note over Editor: Checks: <br/>Are ltik & cookies valid? (within lti.js) <br/>Is dataToken set? <br/>Then: <br/>Creates session id (deeplinkFlowId) in database. 
    Editor->>Browser: "Login Request" auto form<br/>+iss, +target_link_uri, +login_hint=editor,<br/> +client_id=editor, +lti_deployment_id=2, +lti_message_hint
    Note over Browser: Sets cookie: deeplinkFlowId
    Browser->>Edusharing: Form is automatically submitted<br/>GET {edusharing}/rest/lti/v13/oidc/login_initiations
    Note over Edusharing: Checks: <br/>Is iss & client_id allowed to launch Edusharing as tool? <br/>Is target_link_uri the correct lti launch uri of this tool?
    Edusharing->>Browser: "Authentication Request" auto form<br/>+nonce, +state, +lti_message_hint,<br/>+redirect_uri={edusharing}/rest/lti/v13/lti13, +client_id=editor<br/>
    Browser->>Editor: Form is automatically submitted<br/>GET /platform/login<br/>+cookie:deeplinkFlowId
    Note over Editor: Checks: <br/>Does login_hint match what was sent? (TODO)<br/>Is this client_id and redirect_uri allowed to launch as a tool on this platform? <br/>Is the deepllinkFlowId cookie matching an entry in the database? <br/>Then: <br/>Creates id_token <br/>Updates database entry for this deeplinkFlowId with nonce and state values. 
    Editor->>Browser: "Authentication Response containing LTI Deep Linking Request" auto form<br/>+id_token, +state
    Browser->>Edusharing: Form is automatically submitted<br/>POST {edusharing}/rest/lti/v13/lti13
    Note over Edusharing: Checks: <br/>Does state match what was sent? <br/>Is id_token signature valid? <br/>Does nonce value in id_token match what was sent? <br/>Is iss allowed? 
    Edusharing->>Editor: GET /platform/keys
    Editor->>Edusharing: Public keys to check it_token signature
    Note over Edusharing: Edusharing might present the user with possible resources to embed. Blocks until user made a selection. 
    Edusharing->>Browser: "LTI Deep Linking Response" auto form<br/>+jwt, +state
    Browser->>Editor: Form is automatically submitted<br/>POST /platform/done<br/>+cookie:deeplinkFlowId
    Note over Editor: Checks: <br/>jwt param is present and valid? <br/>deeplinkFlowId can be found in database session info? <br/>State is valid? <br/>Then: <br/>Delete deeplinkFlowId session in database
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/jwks
    Edusharing->>Editor: Public keys to check jwt
    Editor->>Browser: HTML containing script that sends repositoryId and nodeId to the parent of the iframe. 
    Note over Browser: Iframe is closed. Editor plugin frame for edusharing resource continues now. 
    Browser->>Editor: GET /lti/get-embed-html<br/>+nodeId, +repositoryId<br/>+Authorization: Bearer {ltik}, +cookie:deeplinkFlowId
    Editor->>Edusharing: GET /edu-sharing/rest/lti/v13/details/serlo-edusharing/{nodeId}<br/>+displayMode=inline, +jwt
    Edusharing->>Editor: HTML snippet
    Editor->>Browser: HTML snippet
    Note over Browser: HTML snipped is displayed within the editor plugin frame. 
```

- **ltik**: Created by lti.js after successfully launching the editor as a LTI tool. Contains information like: The user who launched the tool. The platform. The context the tool was opened from: In this case the nodeId of the resource on edu-sharing that was opened with the editor. The ltik is a JWT signed with a secret key. Secret key is set in Provider.setup(...), see: https://cvmcosta.me/ltijs/#/provider?id=setting-up-ltijs This token is shared with the browser.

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
- **target_link_uri**: Final tool uri for the LTI launch. For edu-sharing: .../edu-sharing/rest/lti/v13/lti13
- **dataToken**: Supplied by edu-sharing during the lti launch of the editor. Sent back to edu-sharing in some interactions. Used by edu-sharing to check for correct sender of messages. Does not have to be processed in any way outside of edu-sharing, just send it back when edu-sharing expects it. 
- **nodeId**: Id of a file in edu-sharing. During the launch of the Serlo Editor the nodeId is the file that was opened in edu-sharing with the editor. Example: 604f62c1-6463-4206-a571-8c57097a54ae. When embedding content from edu-sharing in the editor, the nodeId will be the id of the file that you embed. Example: 960c48d0-5e01-45ca-aaf6-d648269f0db2
- **lti_message_hint**: A hint built from the triplet user, nodeID, dataToken. Checked during /platform/login.
- **deeplinkFlowId**: Cookie set in the browser that refers to a session on the editor server during the deep linking flow.
- **lti_deployment_id**: The id of the deployment of the Serlo Editor at edu-sharing.
- **nonce**: Value that uniquely identifies this Authentication Request. Coming from the tool server. Needs to be included in the id_token in the response to the Authentication Request. 
See: https://www.imsglobal.org/spec/security/v1p0/#step-2-authentication-request
- **state**: Used to maintain state between request and callback on the edu-sharing server. Can be used to set a cookie for edu-sharing to prevent CSRF attacks. Serlo Editor just sends it back as it is.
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
- **jwt**: JWT coming from edu-sharing. Later used to authenticate the access to a certain nodeID on edusharing. Sent within the Deep Linking response. Array content_items lists all resources on edu-sharing that should be embedded. In the example, the nodeID 960c48d0-5e01-45ca-aaf6-d648269f0db2 should be embedded. 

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
        "repositoryId": "serlo-edu-sharing",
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