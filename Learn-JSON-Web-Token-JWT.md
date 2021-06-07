# JSON Web Token JWT

<!-- DOCGEN START --><nav class='doctop'><a href='Learn-JSON-Javascript-Object-Notation-Schema' class='prev'><span>←</span> <small>Learn-JSON-Javascript-Object-Notation-Schema</small></a><span> | </span><a href='Learn-Mastering-the-URL' class='next'><small>Learn-Mastering-the-URL</small> <span>→</span></a></nav><!-- DOCGEN END -->


   The "iss" (issuer) claim identifies the principal that issued the
   JWT.  The processing of this claim is generally application specific.
   The "iss" value is a case-sensitive string containing a StringOrURI
   value.  Use of this claim is OPTIONAL.

4.1.2.  "sub" (Subject) Claim

   The "sub" (subject) claim identifies the principal that is the
   subject of the JWT.  The claims in a JWT are normally statements
   about the subject.  The subject value MUST either be scoped to be
   locally unique in the context of the issuer or be globally unique.
   The processing of this claim is generally application specific.  The
   "sub" value is a case-sensitive string containing a StringOrURI
   value.  Use of this claim is OPTIONAL.

4.1.3.  "aud" (Audience) Claim

   The "aud" (audience) claim identifies the recipients that the JWT is
   intended for.  Each principal intended to process the JWT MUST
   identify itself with a value in the audience claim.  If the principal
   processing the claim does not identify itself with a value in the
   "aud" claim when this claim is present, then the JWT MUST be
   rejected.  In the general case, the "aud" value is an array of case-
   sensitive strings, each containing a StringOrURI value.  In the
   special case when the JWT has one audience, the "aud" value MAY be a
   single case-sensitive string containing a StringOrURI value.  The
   interpretation of audience values is generally application specific.
   Use of this claim is OPTIONAL.

4.1.4.  "exp" (Expiration Time) Claim

   The "exp" (expiration time) claim identifies the expiration time on
   or after which the JWT MUST NOT be accepted for processing.  The
   processing of the "exp" claim requires that the current date/time
   MUST be before the expiration date/time listed in the "exp" claim.

# ID Token

   `iss`
   REQUIRED. Issuer Identifier for the Issuer of the response. The iss value is a case sensitive URL using the https scheme that contains scheme, host, and optionally, port number and path components and no query or fragment components.
   `sub`
   REQUIRED. Subject Identifier. A locally unique and never reassigned identifier within the Issuer for the End-User, which is intended to be consumed by the Client, e.g., 24400320 or AItOawmwtWwcT0k51BayewNvutrJUqsvl6qs7A4. It MUST NOT exceed 255 ASCII characters in length. The sub value is a case sensitive string.
   `aud`
   REQUIRED. Audience(s) that this ID Token is intended for. It MUST contain the OAuth 2.0 client_id of the Relying Party as an audience value. It MAY also contain identifiers for other audiences. In the general case, the aud value is an array of case sensitive strings. In the common special case when there is one audience, the aud value MAY be a single case sensitive string.
   `exp`
   REQUIRED. Expiration time on or after which the ID Token MUST NOT be accepted for processing. The processing of this parameter requires that the current date/time MUST be before the expiration date/time listed in the value. Implementers MAY provide for some small leeway, usually no more than a few minutes, to account for clock skew. Its value is a JSON number representing the number of seconds from 1970-01-01T0:0:0Z as measured in UTC until the date/time. See RFC 3339 [RFC3339] for details regarding date/times in general and UTC in particular.
   `iat`
   REQUIRED. Time at which the JWT was issued. Its value is a JSON number representing the number of seconds from 1970-01-01T0:0:0Z as measured in UTC until the date/time.
   `auth_time`
   Time when the End-User authentication occurred. Its value is a JSON number representing the number of seconds from 1970-01-01T0:0:0Z as measured in UTC until the date/time. When a max_age request is made or when auth_time is requested as an Essential Claim, then this Claim is REQUIRED; otherwise, its inclusion is OPTIONAL. (The auth_time Claim semantically corresponds to the OpenID 2.0 PAPE [OpenID.PAPE] auth_time response parameter.)
   `nonce`
   String value used to associate a Client session with an ID Token, and to mitigate replay attacks. The value is passed through unmodified from the Authentication Request to the ID Token. If present in the ID Token, Clients MUST verify that the nonce Claim Value is equal to the value of the nonce parameter sent in the Authentication Request. If present in the Authentication Request, Authorization Servers MUST include a nonce Claim in the ID Token with the Claim Value being the nonce value sent in the Authentication Request. Authorization Servers SHOULD perform no other processing on nonce values used. The nonce value is a case sensitive string.
   `acr`
   OPTIONAL. Authentication Context Class Reference. String specifying an Authentication Context Class Reference value that identifies the Authentication Context Class that the authentication performed satisfied. The value "0" indicates the End-User authentication did not meet the requirements of ISO/IEC 29115 [ISO29115] level 1. Authentication using a long-lived browser cookie, for instance, is one example where the use of "level 0" is appropriate. Authentications with level 0 SHOULD NOT be used to authorize access to any resource of any monetary value. (This corresponds to the OpenID 2.0 PAPE [OpenID.PAPE] nist_auth_level 0.) An absolute URI or an RFC 6711 [RFC6711] registered name SHOULD be used as the acr value; registered names MUST NOT be used with a different meaning than that which is registered. Parties using this claim will need to agree upon the meanings of the values used, which may be context-specific. The acr value is a case sensitive string.
   `amr`
   OPTIONAL. Authentication Methods References. JSON array of strings that are identifiers for authentication methods used in the authentication. For instance, values might indicate that both password and OTP authentication methods were used. The definition of particular values to be used in the amr Claim is beyond the scope of this specification. Parties using this claim will need to agree upon the meanings of the values used, which may be context-specific. The amr value is an array of case sensitive strings.
   `azp`
   OPTIONAL. Authorized party - the party to which the ID Token was issued. If present, it MUST contain the OAuth 2.0 Client ID of this party. This Claim is only needed when the ID Token has a single audience value and that audience is different than the authorized party. It MAY be included even when the authorized party is the same as the sole audience. The azp value is a case sensitive string containing a StringOrURI value.


```JSON
{
    "iss": "https://server.example.com",
    "sub": "24400320",
    "aud": "s6BhdRkqt3",
    "nonce": "n-0S6_WzA2Mj",
    "exp": 1311281970,
    "iat": 1311280970,
    "auth_time": 1311280969,
    "acr": "urn:mace:incommon:iap:silver"
}
```


[https://openid.net/specs/openid-connect-core-1_0.html]()

# id_token OAuth2 authorization aliconnect.nl
- `iss`: Issuer, `https://aliconnect.nl`
- `sub`: Subject, id of user or device item, `user` or `device`
- `azp`: Authorized party - the party to which the ID Token was issued, `host` or `domain`
- `nonce`: Value used to associate a Client session with an ID Token, must be verified
- `auth_time`: Time when the authentication occurred
- `iat`: Issued At; `time()`
- `exp`: Expiration Time; `time() + $expire_seconds`, can be 1 week, 1 month or 6 monts

## Optional properties based on scope
- `name`: Full name
- `given_name`: Given name(s) or first name(s)
- `family_name`: Surname(s) or last name(s)
- `middle_name`: Middle name(s)
- `nickname`: Casual name
- `preferred_username`: Shorthand name by which the End-User wishes to be referred to
- `profile`: Profile page URL
- `picture`: Profile picture URL
- `website`: Web page or blog URL
- `email`: Preferred e-mail address
- `email_verified`: True if the e-mail address has been verified; otherwise false
- `gender`: Gender
- `birthdate`: Birthday
- `zoneinfo`: Time zone
- `locale`: Locale
- `phone_number`: Preferred telephone number
- `phone_number_verified`: True if the phone number has been verified; otherwise false
- `address`: Preferred postal address
- `updated_at`: Time the information was last updated

# access_token OAuth2 authorization aliconnect.nl
- `iss`: Issuer, `https://aliconnect.nl`
- `sub`: Subject, id of user or device item, `user` or `device`
- `azp`: Authorized party, `host` or `domain`
- `aud`: Audience, `host` or `domain` or `system`
- `client_id`: Client Identifier; id of the client item. `application`
- `scope`: Scope Values: f.e. `website:read`
- `sid`: Session ID
- `iat`: Issued At; `time()`
- `exp`: Expiration Time; `time()+3600`, 1 hour for access to the *API*

## code OAuth2 authorization aliconnect.nl
To retrieve an `access_token` a code will be exchanged. This code consists of:
- `iss`: Issuer, `https://aliconnect.nl`
- `sub`: Subject, id of user or device item, `user` or `device`
- `azp`: Authorized party, `host` or `domain`
- `aud`: Audience, `host` or `domain` or `system`
- `client_id`: Client Identifier; id of the client item. `application`
- `scope`: Scope Values: f.e. `website:read`
- `sid`: Session ID
- `iat`: Issued At; `time()`
- `exp`: Expiration Time; `time()+60`, only 60 seconds during authentication flow.
This code is only send to a predifined `redirect_uri`. Does not contain any secret verifications. It is a base64 encoded json string.

# Other JWT Claims

- `jti`: JWT ID
- `nbf`: Not Before
- `sub_jwk`: Public key used to check the signature of an ID Token
- `at_hash`: Access Token hash value
- `c_hash`: Code hash value
- `acr`: Authentication Context Class Reference
- `amr`: Authentication Methods References
- `cnf`: Confirmation
- `sip_from_tag`: SIP From tag header field parameter value
- `sip_date`: SIP Date header field value
- `sip_callid`: SIP Call-Id header field value
- `sip_cseq_num`: SIP CSeq numeric header field parameter value
- `sip_via_branch`: SIP Via branch header field parameter value
- `orig`: Originating Identity String
- `dest`: Destination Identity String
- `mky`: Media Key Fingerprint String
- `events`: Security Events
- `toe`: Time of Event
- `txn`: Transaction Identifier
- `rph`: Resource Priority Header Authorization
- `sid`: Session ID
- `vot`: Vector of Trust value
- `vtm`: Vector of Trust trustmark URL
- `attest`: Attestation level as defined in SHAKEN framework
- `origid`: Originating Identifier as defined in SHAKEN framework
- `act`: Actor
- `may_act`: Authorized Actor - the party that is authorized to become the actor
- `jcard`: jCard data

## JWT Confirmation Methods

- `jwk`: JSON Web Key Representing Public Key
- `jwe`: Encrypted JSON Web Key
- `kid`: Key Identifier
- `jku`: JWK Set URL
- `x5t#S256	X.509`: Certificate SHA-256 Thumbprint


## Example aliconnect.nl
```json
{
    "iss": "https://aliconnect.nl",
    "sub": 123412341,
    "azp": 999999999,
    "client_id": 23452345234,
    "iat": 234523452345,
    "exp": 234523452345,
    "scope": "website:read",
}
```


## Example
```json
{
	"iss": "https://server.example.com",
	"aud": "https://client.example.org",
	"exp": 1361398824,
	"cnf": {
		"jwk": {
			"kid": 3452345234523,
			"kty": "EC",
			"use": "sig",
			"crv": "P-256",
			"x": "18wHLeIgW9wVN6VD1Txgpqy2LszYkMf6J8njVAibvhM",
			"y": "-V4dS4UaLMgP_4fY4j8ir7cl1TXlFdAgcx55o7TkcSA"
		}
	}
}
```

# More information
- [JWT specification](https://www.iana.org/assignments/jwt/jwt.xhtml)


![Profile](images/mvankampen.jpg) <br> Max van Kampen <br> CEO, Founder, Alicon, Aliconnect <br> [max.van.kampen@alicon.nl](mailto:max.van.kampen@alicon.nl)


<!-- DOCGEN START --><nav class='doctop'><a href='Learn-JSON-Javascript-Object-Notation-Schema' class='prev'><span>←</span> <small>Learn-JSON-Javascript-Object-Notation-Schema</small></a><span> | </span><a href='Learn-Mastering-the-URL' class='next'><small>Learn-Mastering-the-URL</small> <span>→</span></a></nav><!-- DOCGEN END -->

