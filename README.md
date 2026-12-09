<h1 align="center">kratos-allowlist</h1>

<p align="center">
  <strong>An Ory Kratos webhook for restricting registration to email addresses on your company's domains, with a message on the form for an address it refuses.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/kratos-allowlist/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/kratos-allowlist/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/kratos-allowlist/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/kratos-allowlist?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/kratos-allowlist?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/kratos-allowlist"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="go.mod"><img alt="Go version" src="https://img.shields.io/github/go-mod/go-version/meysam81/kratos-allowlist?logo=go&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/kratos-allowlist/pkgs/container/kratos-allowlist"><img alt="Image built FROM scratch" src="https://img.shields.io/badge/image-FROM%20scratch-2496ED?logo=docker&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/kratos-allowlist/pkgs/container/kratos-allowlist"><img alt="linux/amd64 and linux/arm64" src="https://img.shields.io/badge/arch-amd64%20%7C%20arm64-2496ED?logo=linux&logoColor=white&style=flat-square"></a>
  <a href="#verify-the-image"><img alt="Image signed with cosign" src="https://img.shields.io/badge/signed-cosign-5b3cc4?logo=sigstore&logoColor=white&style=flat-square"></a>
</p>

If you run [Ory Kratos](https://www.ory.sh/kratos/) for an internal tool, anyone who can reach the
registration page can create an account. Kratos has no setting for an email-domain allowlist. It
does have [web hooks](https://www.ory.sh/docs/kratos/hooks/configure-hooks): Kratos sends the new
user's email address to a URL and refuses the registration if the answer is an error.
kratos-allowlist is a service for that URL: you give it your domains, and it compares the domain of
each address with that list.

Kratos can also do this without a service: a `pattern` regular expression next to
`"format": "email"` in the identity schema applies to every registration method
([Ory docs](https://www.ory.sh/docs/kratos/manage-identities/customize-identity-schema)). If a
regex is enough for you, use that. This webhook keeps the list in one environment variable.

Here it is with one allowed domain. The responses are from a real run, with the headers left out;
the allowed domain, which has to be one with mail servers, is shown as `your-company.com`:

```sh
curl -X POST localhost:8080/v1/validate -d '{"email":"alice@your-company.com"}'
```

```text
HTTP 200
{"identity":{"metadata_admin":{"domain_authorized":"true"}}}
```

```sh
curl -X POST localhost:8080/v1/validate -d '{"email":"mallory@example.org"}'
```

```text
HTTP 400
{"messages":[{"instance_ptr":"#/traits/email","messages":[{"id":1001,"text":"Registration is restricted to authorized domains. Domain 'example.org' is not allowed.","type":"error"}]}]}
```

The `400` body is the shape Kratos documents for a webhook that blocks a flow, so the user sees the
text next to the email field. It is one static Go binary in a `FROM scratch` image.

## Quick start

```sh
docker run --rm -d --name kratos-allowlist -p 8080:8080 \
  -e ALLOWED__DOMAINS="your-company.com your-other-company.org" \
  ghcr.io/meysam81/kratos-allowlist
```

Send it the request Kratos would send, once with an address on your domains and once with one that
is not:

```sh
curl -i -X POST localhost:8080/v1/validate -d '{"email":"alice@your-company.com"}'
curl -i -X POST localhost:8080/v1/validate -d '{"email":"mallory@example.org"}'
```

The first answers `200`, the second `400` with the message shown above. Stop it with
`docker stop kratos-allowlist`. Your domains need MX records, so `example.com` itself will not
pass (see below).

## Connect Kratos

Add the hook to the `password` registration method:

```yaml
selfservice:
  flows:
    registration:
      after:
        password:
          hooks:
            - hook: web_hook
              config:
                url: http://localhost:8080/v1/validate
                method: POST
                body: https://gist.github.com/meysam81/9b6b63d0530987a9236d43d21cbec713/raw/513535c2c30eade74537d85d757edd4c1fc18b73/email.jsonnet
                response:
                  parse: true
```

`body` is a Jsonnet template that turns Kratos's context into the request the service reads. This
one is a public gist with exactly this content, and you can host your own copy or inline it:

```jsonnet
function(ctx) {
  email: ctx.identity.traits.email,
}
```

`response.parse: true` makes Kratos read the response, which is how the message reaches the
form. Change `url` to wherever the service runs.

The hook is attached to one registration method. Add the same hook under every other method you
enable (`oidc`, `code`, `passkey`), or people can register through those without being checked.
The identity-schema `pattern` above does not have this gap.

## Configuration

| Variable           | Default | Meaning                                                         |
| ------------------ | ------- | --------------------------------------------------------------- |
| `ALLOWED__DOMAINS` |         | Email domains to let through, separated by spaces (not commas). |
| `PORT`             | `8080`  | Port to listen on.                                              |

## What it does

- A domain matches if the part after `@` equals one of yours, ignoring case. `Alice@COMPANY.com`
  and `alice+tag@company.com` pass. A subdomain does not: `bob@mail.company.com` is refused unless
  `mail.company.com` is on the list.
- A body that is not JSON gets `400` with `{"error":"invalid request body"}`.
- Set `ALLOWED__DOMAINS`. With it unset, no domain is on the list, although the startup log says
  "accepting all domains".
- Before the domain check it inspects the address itself: its syntax, whether its domain has MX
  records, and whether it is a disposable, role (`info@`, `admin@`) or free-mail (`gmail.com`)
  address. Only an address that passes all of that and is on an allowed domain gets the success
  reply shown above, so a free-mail domain cannot usefully be put on the list, and the host needs
  outbound DNS.
- `GET /healthz` returns `200` with a small JSON body and `GET /metrics` serves Prometheus
  metrics, on the same port as `/v1/validate`. Keep both off the public route.

## What it does not do

- It is not authentication. It sees only the email string Kratos sends and never checks that the
  person owns the mailbox. Turn on Kratos's own email verification for that.
- It keeps no list of users. The domain list is held in memory and read once at start.
- It only answers to Kratos. Anything else that can reach `/v1/validate` gets the same answers, so
  do not expose the port publicly.

## Images and releases

`ghcr.io/meysam81/kratos-allowlist:latest` is the newest CI build, including builds of pull
requests, not the newest release. Pin a release, `ghcr.io/meysam81/kratos-allowlist:v<version>`.
Prefer a binary? Every [release](https://github.com/meysam81/kratos-allowlist/releases) has
archives for Linux, macOS and Windows.

### Verify the image

Release images are built for `linux/amd64` and `linux/arm64` by this repository's `ci` workflow
and signed with [cosign](https://docs.sigstore.dev/cosign/system_config/installation/), without a
long-lived key:

```sh
cosign verify ghcr.io/meysam81/kratos-allowlist:v<version> \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity https://github.com/meysam81/kratos-allowlist/.github/workflows/ci.yml@refs/heads/main
```

## Security

Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If kratos-allowlist saved you from writing this webhook yourself, a
[star](https://github.com/meysam81/kratos-allowlist) helps other people find it.
