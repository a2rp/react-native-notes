# Chapter 036: Security, Secrets, and Safe Data

## Goals

By the end of this chapter, you will be able to:

- Explain why a mobile app bundle cannot keep a secret.
- Choose storage based on the sensitivity of the data.
- Protect requests, authentication, logs, and deep links.
- Use permissions and dependencies carefully.
- Understand why client-side checks do not replace server-side security.

> These notes teach general engineering practices, not a security audit. For sensitive financial, health, identity, or regulated data, involve qualified security and privacy reviewers.

## 1. Assume client code can be inspected

The app runs on a device controlled by its user. A determined person can inspect its JavaScript bundle, assets, configuration, local files, and network behavior. Obfuscation may make inspection harder, but it does not turn a client app into a secret vault.

Never place a private API key, signing secret, database password, or server credential in source code or a value that is bundled into the app. A value with an `EXPO_PUBLIC_` prefix is explicitly embedded in client code. It is suitable for public configuration such as an API base URL, not a secret. See [Expo environment variables](https://docs.expo.dev/guides/environment-variables/) and [React Native Security](https://reactnative.dev/docs/security).

If a third-party service needs a private key, send the app's request to your own server or serverless function. Keep the key on the server, validate the user there, and enforce limits there.

## 2. Authentication and authorization

Authentication answers “Who is this user?” Authorization answers “May this user perform this action?” The server must make authorization decisions. Hiding an admin button in the app is not access control; a modified client can still send the request.

For sign-in through an identity provider, use a well-maintained OAuth/OpenID Connect flow intended for native apps. PKCE helps protect authorization-code exchange. Do not invent your own password or token protocol.

Use short-lived access tokens where practical and refresh them through a secure, server-supported flow. Handle expired sessions gracefully: clear local user state as appropriate and ask the user to sign in again. Chapter 016 covers navigation and deep links; this chapter focuses on their security.

## 3. Store data according to sensitivity

Different storage has different protections:

- **AsyncStorage:** convenient asynchronous key-value storage, but unencrypted. Use for non-sensitive preferences or cache data, not secrets.
- **Secure storage:** platform-backed secure storage, suitable for small sensitive values such as tokens. Expo SecureStore is one option; see its current platform limitations.
- **Database/file storage:** useful for structured or larger data, but you must consider encryption, access controls, retention, backups, and deletion.
- **Memory only:** avoids writing some data to disk, though it disappears when the app process ends.

Example: a theme preference can usually be stored in AsyncStorage. A refresh token should use a secure-storage mechanism and still be protected by server revocation and expiry policies.

Do not persist an entire application state tree without reviewing its contents. A global state store may contain tokens or private profile data that should not be written to ordinary storage.

## 4. Use HTTPS and validate server responses

Send API traffic through HTTPS. Never send credentials over plain HTTP. Treat every response as untrusted input: validate shape, range, and expected values before using it. Validate sensitive operations on the server too; a malicious client can bypass local checks.

For example, client-side form validation improves usability, but the backend must still reject an invalid price, unauthorized account ID, or out-of-range quantity. The app should show a friendly error without exposing internal server details.

Certificate pinning can reduce some interception risks in particular threat models, but it adds operational complexity: certificate rotation can break older installed apps. Evaluate it with security experts and have a rotation plan rather than adding it by default.

## 5. Treat deep links as untrusted input

Links can be opened by other apps, web pages, QR codes, or messages. Validate the path and parameters before navigating. Do not put access tokens, passwords, private personal data, or one-time credentials in URLs. A custom URL scheme can be claimed by another app; verified universal/app links improve domain association but still do not replace validation.

Safe example:

```text
myapp://products/42
```

The app should validate that `42` is a valid product identifier and then fetch the product using the signed-in user's authorization. Avoid links like:

```text
myapp://login?access_token=secret-value
```

## 6. Request only permissions the feature needs

Ask for camera, photo, location, microphone, contacts, or notification access only when the corresponding feature needs it. Explain why in plain language and handle denial without breaking unrelated features.

Do not collect sensitive data simply because an API makes it available. Minimize what you request, what you transmit, and how long you keep it. Give users a clear way to sign out and, where appropriate, delete their local data or account.

## 7. Keep logs and analytics privacy-aware

Logs and crash reports can accidentally collect secrets. Before sending diagnostic data, remove tokens, passwords, private messages, payment details, and unnecessary identifiers. Use a short-lived internal request ID to correlate errors when possible.

Bad:

```ts
console.log('Login request', { email, password, accessToken });
```

Better:

```ts
console.info('Login attempt started', { requestId: 'req-82af' });
```

Avoid putting sensitive values into error messages, analytics properties, URL query strings, screenshots, or clipboard content. Review what third-party SDKs collect and update privacy disclosures to match actual behavior.

## 8. Protect the supply chain

Every dependency is code that may run in your app. Use maintained packages, review permissions and native configuration, keep versions updated, and remove packages that are no longer used. Pin or lock dependency versions through the project's lockfile and review changes during upgrades.

Do not paste commands that execute unknown scripts without understanding their source. For custom native code, review how the package accesses device APIs and data. Chapter 048 covers dependencies and maintenance.

## 9. A practical security review

For a feature that stores user data, ask:

1. What data is collected, and is each field necessary?
2. Is the data secret, personal, or regulated?
3. Where is it stored, and is it encrypted where required?
4. Does the server enforce ownership and authorization on every request?
5. Could a log, crash report, URL, screenshot, or analytics event expose it?
6. How are sessions expired, revoked, and deleted at sign-out?
7. How do you respond to a compromised device or credential?

Security is layered. HTTPS, secure storage, and a hidden button each address different risks; none alone makes an app secure.

## Exercises

1. Can an `EXPO_PUBLIC_API_KEY` be used as a private secret? Why?
2. Which storage is suitable for a display preference? Which is a better place for a small authentication token?
3. Why is hiding a button not sufficient authorization?
4. What is wrong with placing an access token in a deep link?

### Exercise answers

1. No. Expo inlines `EXPO_PUBLIC_` values into the client bundle, which users can inspect.
2. AsyncStorage is usually fine for a non-sensitive preference. Use a secure-storage mechanism for a token, with server-side expiry and revocation as well.
3. A modified client can call the endpoint directly. The server must check the user's identity and permissions on every protected operation.
4. URLs can be exposed in logs, messages, browser history, or intercepted by another app; custom schemes are not exclusive. Keep credentials out of links.

## Challenge: review a profile screen

An app stores a refresh token in AsyncStorage, logs complete API request objects, places a reset token in a deep link, and checks whether a user is an admin only in the UI. Write a safer redesign.

### Challenge answer: suggested redesign

1. Move the refresh token to platform-backed secure storage and implement expiry/revocation with the server.
2. Remove credentials and private fields from logs; log a request ID and safe error category instead.
3. Replace the reset-token deep link with a short-lived, single-use, server-validated flow that does not expose a reusable credential in a URL. Use verified app/universal links where appropriate and validate all parameters.
4. Enforce admin authorization on the server for every privileged API call. The app may still hide unavailable controls for a better interface.
5. Use HTTPS, validate responses, and avoid returning sensitive profile data the screen does not need.
6. Define sign-out, token revocation, local cache deletion, and data retention behavior.
7. Test denied permissions, expired sessions, tampered IDs, replayed reset links, and redaction in logs.

## Key takeaways

- Anything shipped in the app should be treated as visible to its user.
- Keep private keys on a server; client environment variables are public configuration.
- Store only necessary data and choose storage by sensitivity.
- The backend must enforce authorization even when the UI hides an action.
- Keep secrets out of logs, analytics, URLs, and deep links.
- Security needs layers, testing, dependency maintenance, and clear data-retention decisions.

## References

- [React Native Security](https://reactnative.dev/docs/security)
- [Expo environment variables](https://docs.expo.dev/guides/environment-variables/)
- [Expo SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)
- [Expo API Routes security](https://docs.expo.dev/router/web/api-routes/)
- [OWASP Mobile Application Security](https://mas.owasp.org/)
