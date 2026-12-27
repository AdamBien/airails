---
name: zsigv4
description: Call AWS services from zero-dependency Java without the AWS SDK by copying zsigv4 (one source file, AWS Signature Version 4 for java.net.http) into the project. Use whenever a Java CLI script, zb project, or any dependency-free Java program has to reach AWS — Bedrock, Polly, STS, DynamoDB, SQS, SNS, Secrets Manager, Lambda, an IAM-protected API Gateway or function URL — and before adding software.amazon.awssdk to such a project. Triggers on "zsigv4", "SigV4", "Signature Version 4", "sign AWS request", "AWS without SDK", "call AWS from Java", "AWS SDK" in a zero-dependency project, "Bedrock from a script", "AWS REST API". Not for Amazon S3, presigned URLs, or projects that already use the AWS SDK.
argument-hint: "[project and the AWS service it should call]"
---

Call an AWS service from a zero-dependency Java application using $ARGUMENTS. Apply all rules below.

## What is zsigv4

zsigv4 is a single Java class, `ZSigV4`, that signs requests with [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html) for `java.net.http`. It reads credentials and region from the environment, returns a signed `HttpRequest.Builder`, and classifies the answers with which AWS refuses a request. It is a source-reuse project: the file is copied into the source tree, not consumed as a dependency.

- Source: https://github.com/AdamBien/zsigv4
- Requires: Java 25 (the file uses `import module`)
- Verified against the signatures AWS publishes in its Signature Version 4 test suite

Two reflexes are wrong in a zero-dependency project, and this skill replaces both:

- adding `software.amazon.awssdk` ends the zero-dependency build: no zb, no single-file script
- writing a signer from memory fails on details that only show against the real service: the path is encoded twice, the query is sorted after encoding, a space is `%20` and never `+`, header values are trimmed, the session token is a signed header

## When It Fits

zsigv4 fits when the program sends a request, gets an answer that fits into memory, and finds its credentials in the environment. It does not cover:

| Not covered | Why |
|---|---|
| Amazon S3 | signs with an `x-amz-content-sha256` header and encodes the path once |
| presigned URLs, Signature Version 4A | different signing schemes |
| event-stream answers (Bedrock `ConverseStream`, Transcribe streaming) | the request signs, nothing decodes the binary event framing |
| credentials outside the environment (`~/.aws`, EC2 instance role, ECS task role) | only environment variables are read |
| large or streamed uploads | the payload is a `byte[]` |
| a path with dot segments (`/a/../b`) | not removed before signing |

When the task needs one of these, say so and let the user choose between the AWS SDK and a narrower task. Do not extend the copy and do not write a second signer next to it — an untested variation of a signing algorithm fails at runtime, against production credentials.

## Source Integration

Copy the file unchanged. Unlike `/zcl`, nothing is trimmed and nothing is adapted: the published tests cover exactly this file, and an unchanged copy is replaced by running the same commands again and updating the recorded version.

**zb and Maven projects** — keep the package structure:

```
commit=$(curl -sf -H "Accept: application/vnd.github.sha" https://api.github.com/repos/AdamBien/zsigv4/commits/HEAD)
curl -sf "https://raw.githubusercontent.com/AdamBien/zsigv4/$commit/src/main/java/airhacks/zsigv4/ZSigV4.java" -o src/main/java/airhacks/zsigv4/ZSigV4.java --create-dirs
echo "$commit"
```

Record the commit in `airhacks/zsigv4/package-info.java`, next to the copied file (`/java-conventions`, Copied Source; declare `@Origin` in the base package unless the application already has it):

```java
@Origin(url = "https://github.com/AdamBien/zsigv4", version = "<first 7 characters of $commit>")
package airhacks.zsigv4;

import <base-package>.Origin;
```

An application without a base package writes `/// Copied from https://github.com/AdamBien/zsigv4, <first 7 characters of $commit>` above the `package` declaration instead of the annotation and its import.

The `package airhacks.zsigv4;` declaration stays. Import with `import airhacks.zsigv4.ZSigV4;`. In a zb project whose source root is the project root, drop the `src/main/java/` prefix.

**Single-file scripts (`/java-cli-script`)** — paste the class into the script with three edits, the only ones allowed:

1. Remove the `package` line.
2. Move `import module java.net.http;` to the top of the script; `import module java.base;` is implicit there and can go.
3. Change `public class ZSigV4` to `static class ZSigV4`. Classes in a compact source file are members of the implicit class, and without `static` the factory methods do not compile.

Put a `/// Copied from https://github.com/AdamBien/zsigv4, <first 7 characters of $commit>` line above the class; without the package it is the only trace of the source. The class adds about 320 lines — when that pushes a script past what one file carries well, switch to `/java-cli-app`.

## Credentials and Region

`ZSigV4.fromEnvironment()` reads:

| Variable | Meaning |
|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | required |
| `AWS_SESSION_TOKEN` | optional, for temporary credentials |
| `AWS_REGION`, then `AWS_DEFAULT_REGION` | region, `us-east-1` when neither is set |
| `AWS_ENDPOINT_URL_<NAME>`, then `AWS_ENDPOINT_URL` | replaces the address of a service, e.g. `AWS_ENDPOINT_URL_BEDROCK_RUNTIME` |

- Credentials come from the environment only. Never read them from arguments, a properties file (`/zcfg`), or source, and never print the `authorization` or `x-amz-security-token` header.
- With AWS IAM Identity Center (SSO) the user exports the signed-in profile first; put this line into the usage text of the application:
  ```
  eval "$(aws configure export-credentials --format env)"
  ```
- AWS Lambda sets the credential and region variables, so the class works inside a function. EC2 and ECS do not.
- Create the `ZSigV4` once at the boundary (`main`) and pass it down. Code that calls `fromEnvironment()` deep inside cannot be tested without real credentials.

## Calling a Service

Every call has the same shape: sign, send, turn every answer without success into a `ZSigV4.Failure`. Write it once per application:

```java
static final Duration TIMEOUT = Duration.ofSeconds(30);

static byte[] call(ZSigV4 access, String service, String method, URI address, Map<String, String> headers, byte[] payload) {
    var request = access.request(service, method, address, headers, payload)
            .timeout(TIMEOUT)
            .build();
    try (var client = HttpClient.newBuilder().connectTimeout(TIMEOUT).build()) {
        var response = client.send(request, HttpResponse.BodyHandlers.ofByteArray());
        if (response.statusCode() / 100 != 2) {
            throw ZSigV4.Failure.from(response);
        }
        return response.body();
    } catch (IOException e) {
        throw ZSigV4.Failure.unavailable(e);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw ZSigV4.Failure.unavailable(e);
    }
}
```

- `service` is the name AWS signs with; `access.endpoint(name)` takes the name that starts the host. They differ for some services, see [Names](#names).
- The given headers are sent and signed. Do not pass `Host` or `Content-Length`: the host is signed automatically and `java.net.http` rejects both.
- No payload is `new byte[0]`.
- `Failure.from` needs the body as `byte[]`, so the handler is always `BodyHandlers.ofByteArray()`.
- A program that sends many requests creates one `HttpClient` and reuses it.

zsigv4 signs; what is signed depends on the protocol of the service. AWS services speak one of three, and the API reference of the service names the operation, the path and the fields. Look the operation up there instead of recalling it.

### REST-JSON

The operation is the method and the path; the body is JSON. Bedrock, Polly, Lambda, SES v2.

```java
var address = URI.create(access.endpoint("bedrock-runtime") + "/model/" + ZSigV4.encoded(modelId) + "/converse");
var body = """
        {"messages":[{"role":"user","content":[{"text":"Hello"}]}]}
        """;
var answer = call(access, "bedrock", "POST", address,
        Map.of("Content-Type", "application/json"), body.getBytes(StandardCharsets.UTF_8));
```

Encode every value placed into the path or the query with `ZSigV4.encoded` — a Bedrock model id contains a `:`. `URLEncoder` alone produces `+` for a space, which AWS does not sign.

```java
var address = URI.create(access.endpoint("polly") + "/v1/voices?LanguageCode=" + ZSigV4.encoded("de-DE"));
var answer = call(access, "polly", "GET", address, Map.of(), new byte[0]);
```

### AWS JSON

Every operation is a `POST` to `/`; the `X-Amz-Target` header names the operation and the content type carries the protocol version. DynamoDB, SQS, Secrets Manager, Systems Manager, CloudWatch Logs, EventBridge.

```java
var headers = Map.of(
        "Content-Type", "application/x-amz-json-1.1",
        "X-Amz-Target", "secretsmanager.GetSecretValue");
var body = """
        {"SecretId":"prod/database"}
        """;
var answer = call(access, "secretsmanager", "POST", access.endpoint("secretsmanager"),
        headers, body.getBytes(StandardCharsets.UTF_8));
```

### Query

Every operation is a `POST` to `/` with a form body carrying `Action` and `Version`; the answer is XML. STS, SNS, IAM.

```java
var form = "Action=Publish&Version=2010-03-31"
        + "&TopicArn=" + ZSigV4.encoded(topicArn)
        + "&Message=" + ZSigV4.encoded(message);
var answer = call(access, "sns", "POST", access.endpoint("sns"),
        Map.of("Content-Type", "application/x-www-form-urlencoded; charset=utf-8"),
        form.getBytes(StandardCharsets.UTF_8));
```

### Bodies and Answers

- Build a JSON body that carries variable values with `/zjson` and parse JSON answers with it. Concatenated or formatted JSON breaks on the first quote in a value.
- Read one value out of an XML answer with a `Pattern`; for more, use `javax.xml.parsers` from the JDK (`import module java.xml;`).
- Operations that return pages answer with a token (`NextToken`, `LastEvaluatedKey`); send it with the next request until the answer carries none.

## Names

| Service | Signs as | Endpoint name | Protocol | `Content-Type` | `X-Amz-Target` / `Version` |
|---|---|---|---|---|---|
| Bedrock Runtime | `bedrock` | `bedrock-runtime` | REST-JSON | `application/json` | |
| Polly | `polly` | `polly` | REST-JSON | `application/json` | |
| Lambda | `lambda` | `lambda` | REST-JSON | `application/json` | |
| SES v2 | `ses` | `email` | REST-JSON | `application/json` | |
| DynamoDB | `dynamodb` | `dynamodb` | AWS JSON | `application/x-amz-json-1.0` | `DynamoDB_20120810.<Operation>` |
| SQS | `sqs` | `sqs` | AWS JSON | `application/x-amz-json-1.0` | `AmazonSQS.<Operation>` |
| Secrets Manager | `secretsmanager` | `secretsmanager` | AWS JSON | `application/x-amz-json-1.1` | `secretsmanager.<Operation>` |
| Systems Manager | `ssm` | `ssm` | AWS JSON | `application/x-amz-json-1.1` | `AmazonSSM.<Operation>` |
| CloudWatch Logs | `logs` | `logs` | AWS JSON | `application/x-amz-json-1.1` | `Logs_20140328.<Operation>` |
| EventBridge | `events` | `events` | AWS JSON | `application/x-amz-json-1.1` | `AWSEvents.<Operation>` |
| STS | `sts` | `sts` | Query | form | `Version=2011-06-15` |
| SNS | `sns` | `sns` | Query | form | `Version=2010-03-31` |

The table saves a lookup for common services; for every other service the API reference is the authority.

**Own hosts.** `endpoint(name)` is a convenience for `https://<name>.<region>.amazonaws.com`. `request` signs any address, so an IAM-protected API Gateway stage (signs as `execute-api`) or Lambda function URL (signs as `lambda`) is called with its own URI.

**Global services.** IAM, Route 53 and CloudFront have one host without a region and sign with `us-east-1`, whatever region the environment names. Give the class its own environment and the address directly:

```java
var environment = new HashMap<>(System.getenv());
environment.put(ZSigV4.REGION, "us-east-1");
var global = ZSigV4.from(environment);
var address = URI.create("https://iam.amazonaws.com/");
```

## Failures

`ZSigV4.Failure` is an unchecked exception with a `kind()`, the `type()` AWS names and a `reason()`.

| Kind | When | What the application does |
|---|---|---|
| `ACCESS_MISSING` | key id or secret key is not in the environment; nothing was sent | name the missing variables, exit non-zero |
| `ACCESS_EXPIRED` | AWS answers `ExpiredToken` | ask the user to sign in and export again, exit non-zero |
| `ACCESS_DENIED` | credentials, signature or permission not accepted; HTTP 401, 403 | report `reason()` — it names the missing permission |
| `THROTTLED` | throttling type or HTTP 429 | retry with a growing pause |
| `UNAVAILABLE` | service not reached or HTTP 5xx | retry with a growing pause |
| `REFUSED` | every other answer without success, e.g. a validation error | report `type()` and `reason()`; a retry sends the same mistake |

- Catch `Failure` once, at the boundary, and print `kind()` and `reason()` to stderr.
- zsigv4 does not retry. Retry only `THROTTLED` and `UNAVAILABLE`, a bounded number of times, and only when the application needs it — a one-shot script reports and exits.

An `ACCESS_DENIED` whose reason does not name a permission points at the request:

| Reason contains | Cause |
|---|---|
| `Credential should be scoped to correct service` | wrong signing name; the message names the right one |
| `Credential should be scoped to a valid region` | region of the environment does not match the host |
| `The request signature we calculated does not match` | a path or query value was not encoded with `ZSigV4.encoded`, or the request was changed after signing |
| `Signature expired` | the clock of the machine is off |

## Tests

The endpoint variables are the seam: point them at a stand-in on localhost and hand the class its own environment. No test needs AWS or real credentials.

```java
import module jdk.httpserver;

var server = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
server.createContext("/", exchange -> {
    var answer = "{\"SecretString\":\"s3cr3t\"}".getBytes(StandardCharsets.UTF_8);
    exchange.sendResponseHeaders(200, answer.length);
    exchange.getResponseBody().write(answer);
    exchange.close();
});
server.start();
var access = ZSigV4.from(Map.of(
        "AWS_ACCESS_KEY_ID", "test",
        "AWS_SECRET_ACCESS_KEY", "test",
        "AWS_ENDPOINT_URL_SECRETSMANAGER", "http://127.0.0.1:" + server.getAddress().getPort()));
```

- Test what the application owns: the path, the target header and the body it sends, and what it makes of an answer and of a refusal (answer with a 400 and an `x-amzn-ErrorType` header). The signature is tested upstream; do not test it again.
- In a zb project the tests are zunit tests — compose with `/zunit`.
- A live check is optional and manual. STS `GetCallerIdentity` needs no permission: an ARN in the answer means AWS accepted the signature.

## Integration Rules

1. Copy `ZSigV4.java` into the project — never add the AWS SDK or another signing library to a zero-dependency project.
2. Keep the copy unchanged; in a single-file script apply only the three edits from [Source Integration](#source-integration).
3. Never write a signer from memory and never extend the copy. When the task is outside [When It Fits](#when-it-fits), report it and let the user decide.
4. Read credentials from the environment only; create the `ZSigV4` once at the boundary and pass it down.
5. Send every request through one `call` method that sets a timeout and turns every answer without success into a `ZSigV4.Failure`.
6. Encode every path and query value with `ZSigV4.encoded`.
7. Take the operation, the path, the target and the fields from the API reference of the service, not from memory.
8. Build and parse JSON with `/zjson`.
9. Handle `Failure` by `kind()` at the boundary; retry only `THROTTLED` and `UNAVAILABLE`.
10. Test against a local stand-in through `AWS_ENDPOINT_URL_<NAME>` and `ZSigV4.from(Map)`.
