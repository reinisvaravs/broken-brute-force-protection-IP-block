# PortSwigger - Broken brute-force protection, IP block

A small Node.js script for the PortSwigger Web Security Academy lab **Broken brute-force protection, IP block**.

The script tests username/password combinations from local wordlists. After two failed candidate attempts, it logs in with the lab's known valid credentials to reset the rate limit.

The script also supports username enumeration, which isn't required for this particular lab. This functionality is included because some labs require it, allowing you to reuse, copy, or adapt the script when needed.

**Use this only in your own PortSwigger lab or another environment where you have explicit permission to test.**

## Requirements

- Node.js 20 or newer
- A running PortSwigger Web Security Academy lab instance
- The lab session cookie
- A username wordlist
- A password wordlist

No external npm packages are required.

## Usage

```bash
node index.js <usernames-wordlist> <passwords-wordlist> <lab-subdomain> <session-cookie>
```

Example:

```bash
node index.js ./usernames.txt ./passwords.txt YOUR-LAB-ID YOUR-SESSION-COOKIE
```

Replace the example values with your lab details. Do not share your session cookie.

## Arguments

| Argument             | Description                                              |
| -------------------- | -------------------------------------------------------- |
| `usernames-wordlist` | Path to a file containing one username per line          |
| `passwords-wordlist` | Path to a file containing one password per line          |
| `lab-subdomain`      | The subdomain portion before `.web-security-academy.net` |
| `session-cookie`     | The value of the lab's `session` cookie                  |

The script targets:

```text
https://<lab-subdomain>.web-security-academy.net/login
```

## How it works

1. Reads both wordlists, trims whitespace, removes blank lines and duplicate entries, and preserves their order.
2. Tests each username/password combination sequentially.
3. After two incorrect candidate attempts, logs in with the lab's known valid credentials (`wiener` / `peter`) to reset the lab's rate limit.
4. Continues with the next candidate combination.
5. Reports successful logins and a final execution summary.

The candidate login requests are intentionally sequential. Do not use `Promise.all()` for these requests: the lab's rate-limit behavior depends on request order. `Promise.all()` is used only to read the two local wordlists concurrently.

## Configuration

These settings are near the top of `index.js`:

```js
const resetUsername = "wiener";
const resetPassword = "peter";
const maxFailedAttemptsBetweenResets = 2;
const requestTimeoutMs = 15_000;
```

The reset credentials and threshold are specific to this lab. Change them only when adapting the script to a lab you are authorized to test.

## Output

The terminal displays candidate attempts, progress, request count, approximate request speed, successful credentials, and a final summary.

## References

- [PortSwigger lab: Broken brute-force protection, IP block](https://portswigger.net/web-security/learning-paths/authentication-vulnerabilities/password-based-vulnerabilities/authentication/password-based/lab-broken-bruteforce-protection-ip-block)
- [PortSwigger authentication lab passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords)
