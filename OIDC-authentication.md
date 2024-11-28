First of all, you need to configure your OIDC connector in your application yaml file.

Mandatory parameters are in bold.

```yaml
  io.vertigo.connectors.oidc.OIDCFeatures:
    features:
      - oidc:
          name: Name of the connector, default 'main'
          **clientName**: Client name as defined in your SSO
          clientSecret: Client name as defined in your SSO (recommended)
          **url**: URL of your SSO provider
          metadataFile: File containing the SSO provider metadata, if not present the metadata will be fetched from the SSO provider on his wellknown url
          jwsAlgorithm: Algorithm used to sign the id token, default 'RS256'
          usePKCE: Use PKCE for the authorization code flow, default 'true'
          dontFailAtStartup: Don't fail at startup if the SSO provider is not available, default 'false'
          logoutRedirectUriParamName: Name of the HTTP parameter to use to forward the redirect URI to the SSO provider on logout 
          logoutIdParamName: Name of the HTTP parameter to use to forward the id token to the SSO provider on logout
          localeParamName: Name of the HTTP parameter to use to forward the locale to the SSO provider (login and logout)
          overrideIssuer: Override expected issuer in the id token. Usefull if your backchannel access is different from the public external url of your SSO, and his wellknown url return the backchannel url as issuer by this way.
          trustStoreUrl: Url of the truststore file containing the SSO certificate
          trustStorePassword: Password of the truststore file
          httpConnectTimeout: Connection timeout in milliseconds
          httpReadTimeout: Read timeout in milliseconds
          skipIdTokenValidation: Skip id token validation, for development purpose only, **do not use in production**
```

Then, you need to configure your application to use the OIDC connector.

```yaml
  io.vertigo.vega.VegaFeatures:
    features:
      - authentication:
          appLoginHandler: myBusinessAuthentificationServices
    featuresConfig:
      - authentication.oidc:
          scopes: Space separated list of scopes to request to the SSO provider, 'openid' is always present
          urlPrefix: Prefix of the URL to protect with OIDC, default '/'
          urlHandlerPrefix: Prefix of the URLs to handle OIDC routes (login, callback and logout), default '/OIDC/'
          externalUrl: Override the external URL of the application, useful if the application is behind a reverse proxy. Else, url is guessed from the inbound request and the 'x-forwarded-proto' if present.
          connectorName: Name of the connector to use, default 'main'
```

At last, you need a service to handle business logic.

```java
public class MyBusinessAuthentificationServices implements Component, OIDCAppLoginHandler {
	@Override
	public String doLogin(final HttpServletRequest request, final Map<String, Object> claims, final OIDCTokens rawResult, final Optional<String> requestedUrl) {
		// business logic to authenticate user from the claims
		return "/";
	}
}
```
