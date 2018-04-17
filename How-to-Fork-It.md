Whether by git submodule or by straight-up fork, the code for the authorizer can be integrated into your own projects.

The function requires two environment variables to be present:

- `AUDIENCE` is [the API for which authentication is intended][]. This is set to `https://api.cimpress.io/` for Cimpress MCP.
- `AUTHORITY` is the base URI at which the authentication provider's JWKS can be found. This is set to `https://cimpress.auth0.com/` for Cimpress MCP.

[the API for which authentication is intended]: https://tools.ietf.org/html/rfc7519#section-4.1.3

The forked authorizer can be configured via CloudFormation or Serverless templates. <sub>([SAM][] does not ergonomically support lambda authorizers. When support lands, this documentation will be updated.)</sub>

[SAM]: https://github.com/awslabs/serverless-application-model

An example Serverless template is very similar to the template for accessing the authorizer via ARN:

```yaml
…
custom:
  <<: &authorizer # This can be repetitive if you have many functions, so use the YAML "anchor" feature.
    name: authorize
    identityValidationExpression: ^Bearer +[-0-9a-zA-Z\._]*$

functions:
  routeRequest:
    handler: handler.routeRequest
    events:
      - http:
          path: routeRequest
          method: POST
          authorizer: *authorizer
  authorize:
    handler: authorizer.default
    description: Authenticates requests to the Cimpress Mass Customization Platform.
    environment:
      AUDIENCE: https://api.cimpress.io/
      AUTHORITY: https://cimpress.auth0.com/

resources:
  Resources:
    AuthFailureGatewayResponse:
      Type: AWS::ApiGateway::GatewayResponse
      Properties:
        StatusCode: '401'
        ResponseType: UNAUTHORIZED
        ResponseTemplates:
          application/json: >
            {"message":$context.error.messageString}
        ResponseParameters:
          gatewayresponse.header.WWW-Authenticate: >-
            'Bearer realm="https://api.cimpress.io/", authorization_uri="https://cimpress.auth0.com/oauth/token"'
          gatewayresponse.header.Link: "'<https://cimpress.auth0.com/oauth/token>;rel=authorization_uri'"
          gatewayresponse.header.Access-Control-Allow-Origin: "'*'"
          gatewayresponse.header.Access-Control-Expose-Headers: "'WWW-Authenticate,Link'"
        RestApiId:
          Ref: 'ApiGatewayRestApi'
…

```
