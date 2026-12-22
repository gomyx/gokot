# gokot

JWT expiry inspection tool: gokot decodes a token locally and tells you in plain words whether it is currently usable and for how long.

## The five minute hunt

An API returns 401 and the token looks fine, because all tokens look like the same wall of characters. The reason is usually an expiry in the past, a not-before in the future or an audience meant for another service. All three are visible in the payload once decoded and the timestamps are turned into something readable.

## Usage

```sh
gokot "$ACCESS_TOKEN"
pbpaste | gokot -
gokot --aud billing-api --leeway 60 token.txt
```

Reading from standard input keeps the value out of shell history.

## What is reported

- Status: valid, expired or not yet valid, with the duration either way.
- Issued, not-before and expiry times in local and UTC.
- Issuer, subject, audience and scopes.
- The signing algorithm and key id from the header.

## Signature

Decoding proves nothing about authenticity. Pass `--key public.pem` or a JWKS file to verify the signature, and without one the output carries an unverified banner. The algorithm is taken from your key and not from the token header, which closes the old trick of switching to a symmetric method or to none.

## Warnings

A token with no expiry, a lifetime longer than a day, sensitive looking data in the payload or an algorithm of none are each pointed out. The payload is only encoded, so anyone holding the token can read it.

## Clock skew

A token rejected as not yet valid moments after issue points to a clock that is behind on the receiving side. `--at` evaluates the token at a chosen instant, so you can ask what the server would have seen at the time in its log.

## Refresh tokens

Opaque tokens are not JWTs, and the tool says so instead of printing decoding errors. Encrypted tokens with five segments show their header only.

## Exit status

0 for a usable token, 1 for expired or premature, 2 for a bad signature and 3 for input that is not a token.

## No network

It never fetches keys on its own. Download the key set yourself, look at it and pass the file. A tool that follows a URL named inside an untrusted token is exactly how verification gets subverted, so there is no option to do it.

## Installing

It is one script using the standard library for decoding, with an optional cryptography package for signature checks.

## Checking many at once

A file with one token per line is processed as a batch, and each gets a single summary line with its subject, status and remaining time. This is handy when service accounts have been issued at different times and someone needs to know which to rotate first. Sorting is by expiry.

## In scripts

`--min-remaining 300` turns the check into a guard that fails when less than five minutes are left, so a long deployment does not start with a credential that will die halfway. The message says how much time remains.

## Redacted output

`--redact` hides claim values while keeping their names and the timing information, which makes the report safe to paste into a support thread. The token itself is never echoed back.

## Time display

Durations are rounded to the two largest units, such as 3 hours 12 minutes, because more precision does not help anyone decide what to do.
