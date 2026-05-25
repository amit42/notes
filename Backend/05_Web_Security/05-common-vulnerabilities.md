# 5.5 — Common Vulnerabilities: SQLi, XSS, CSRF, SSRF, and Friends

> The OWASP Top 10 lists the most common web vulnerabilities. The ones every backend engineer must know cold: **SQL injection**, **XSS** (cross-site scripting), **CSRF**, **SSRF**, **command injection**, and **broken access control**. Each has a clear class of defense — the discipline is applying them everywhere, not just where you remembered.

## 1. SQL Injection — the classic

The attack: untrusted input is concatenated into a SQL query, letting an attacker inject SQL.

### The vulnerability

```python
# DANGEROUS
def get_user(username):
    query = "SELECT * FROM users WHERE username = '" + username + "'"
    return db.execute(query)
```

If `username = "alice' OR '1'='1"`, the query becomes:

```sql
SELECT * FROM users WHERE username = 'alice' OR '1'='1'
```

Returns every user. Worse with `username = "'; DROP TABLE users; --"`:

```sql
SELECT * FROM users WHERE username = ''; DROP TABLE users; --'
```

### The defense: parameterized queries

```python
# SAFE
def get_user(username):
    return db.execute("SELECT * FROM users WHERE username = ?", username)
```

The DB driver handles escaping. The input can never be interpreted as SQL syntax.

**Every modern DB library supports parameterized queries.** Use them always. If you find yourself building SQL strings with `+`, stop.

### ORMs

ORMs (SQLAlchemy, Django ORM, ActiveRecord, Hibernate, Prisma) generate parameterized queries by default. Safe by construction — unless you use raw SQL escapes (some ORMs have a `.raw()` method; review carefully).

### Stored procedures don't save you

Sometimes claimed: "we use stored procs so we're safe." Not if the stored proc concatenates inputs into dynamic SQL. The defense is parameterization, regardless of where the SQL lives.

### Prepared statements behind the scenes

When you call `db.execute("SELECT * FROM users WHERE id = ?", 42)`:

1. The DB receives the **query template** with placeholders.
2. The DB parses, plans, and prepares it.
3. The DB receives the **parameters separately**.
4. Parameters are never interpreted as SQL; they're just values.

This separation makes injection structurally impossible.

## 2. Cross-Site Scripting (XSS)

The attack: untrusted input is rendered in HTML, letting an attacker inject JavaScript that runs in the victim's browser.

Three flavors:

### Reflected XSS

User-supplied input is reflected into the page without escaping:

```python
# DANGEROUS
@app.route('/search')
def search():
    q = request.args.get('q')
    return f"<h1>Results for {q}</h1>"   # not escaped!
```

A URL like `/search?q=<script>steal_cookies()</script>` injects script into the page.

### Stored XSS

User input is saved to the database and rendered later — for many users.

A user posts a comment containing `<script>...</script>`. Everyone who views the comments page runs the script.

Stored XSS is the worst — it persists, affects many users, and doesn't require tricking the victim.

### DOM-based XSS

JavaScript in the browser reads untrusted input (from URL, postMessage, etc.) and inserts it into the DOM unsafely.

```js
document.body.innerHTML = location.hash;   // ← DOM XSS
```

### Defenses

**1. Escape output for context**. HTML, JS, URL, CSS each have different escaping. Use a templating engine that auto-escapes (Jinja, Liquid, React's JSX, Vue templates). 

```html
<!-- Jinja auto-escapes -->
<h1>Hello {{ user_name }}</h1>     <!-- safe even if user_name = "<script>" -->
```

**2. Content Security Policy (CSP)** (chapter 5.3). Even if XSS is injected, CSP blocks unauthorized scripts from running.

**3. Validate input**. Reject obviously dangerous patterns at the boundary. But: validation alone is insufficient — always escape on output too.

**4. HttpOnly cookies**. Even if XSS happens, the session cookie can't be stolen via JS.

**5. Use frameworks correctly**. React, Vue, Angular escape by default. The unsafe escapes (`dangerouslySetInnerHTML`, `v-html`) require explicit opt-in and code review.

## 3. CSRF — Cross-Site Request Forgery

Covered in chapter 5.4. The short version:

**Attack**: an attacker tricks a logged-in user's browser into making a state-changing request to your site.

**Defense**: 
- `SameSite=Strict` or `Lax` on session cookies (modern default).
- CSRF tokens in forms.
- Require non-simple headers (`Authorization`) for state-changing API calls.

## 4. SSRF — Server-Side Request Forgery

The attack: the application makes HTTP requests on the user's behalf (e.g., "fetch this image URL"). An attacker provides a URL pointing at internal resources.

```python
# DANGEROUS
@app.route('/fetch')
def fetch():
    url = request.args.get('url')
    return requests.get(url).text
```

The attacker calls `/fetch?url=http://localhost:6379/` or `http://169.254.169.254/latest/meta-data/` (AWS instance metadata).

Cloud metadata endpoints often expose IAM credentials, network info, etc. Capital One's 2019 breach was an SSRF that exposed S3 credentials.

### Defenses

**1. Allowlist destinations**. Only fetch from specific known hosts.

```python
ALLOWED_HOSTS = {"images.example.com", "cdn.example.com"}
def fetch_image(url):
    host = urlparse(url).hostname
    if host not in ALLOWED_HOSTS:
        raise ValueError("Not allowed")
    return requests.get(url)
```

**2. Block private IP ranges**. Reject URLs resolving to `127.0.0.1`, `10.0.0.0/8`, `169.254.0.0/16`, etc.

**3. Use IMDSv2** on AWS — requires a token, blocks SSRF-style attacks on instance metadata.

**4. Network segmentation** — your application's network should not have direct access to internal services it doesn't legitimately need.

## 5. Command injection

User input passed to a shell command:

```python
# DANGEROUS
def ping_host(host):
    return os.system(f"ping {host}")
```

Input `host = "8.8.8.8; rm -rf /"` runs the destructive command.

### Defenses

**1. Don't use shells**. Use language-native APIs (subprocess with `shell=False`, separate args):

```python
# SAFE
subprocess.run(["ping", "-c", "1", host])
```

**2. Validate inputs**. If you must accept structured input, parse and re-construct.

**3. Sandbox**. If you genuinely need to run user code (a CI runner, e.g.), use containers/VMs with strict resource limits.

## 6. Broken access control

The attack: a user accesses resources they shouldn't (other users' data, admin functions, etc.).

### IDOR — Insecure Direct Object Reference

The app uses object IDs in URLs without checking ownership:

```python
# DANGEROUS
@app.route('/orders/<order_id>')
def get_order(order_id):
    return db.query("SELECT * FROM orders WHERE id = ?", order_id)
```

User Alice with order ID 100 changes URL to `/orders/101` and reads Bob's order.

### Defense: always check ownership

```python
@app.route('/orders/<order_id>')
def get_order(order_id):
    order = db.query("SELECT * FROM orders WHERE id = ?", order_id)
    if order.user_id != current_user.id:
        raise Unauthorized()
    return order
```

Better: incorporate into the query:

```python
db.query("SELECT * FROM orders WHERE id = ? AND user_id = ?", order_id, current_user.id)
```

This is the single most common backend bug class. Every endpoint that accepts a resource ID must verify the current user has access to it.

### Vertical vs horizontal escalation

- **Vertical**: a non-admin user accesses admin endpoints.
- **Horizontal**: user A accesses user B's data.

Both are broken access control. Defend against both.

### Defense in depth

1. **Authentication**: who is this user?
2. **Authorization**: what is this user allowed to do?
3. **Always check both** at every endpoint.
4. **Default-deny**: deny access unless explicitly allowed.

Authorization is hard. Patterns like RBAC (Role-Based Access Control), ABAC (Attribute-Based Access Control), and policy engines (OPA, Cedar) help.

## 7. Insecure cryptographic storage

Storing passwords in plaintext (or with weak hashing) is shockingly common.

### Bad

- Plaintext passwords.
- MD5 / SHA-1 / SHA-256 of password — too fast to hash, easily brute-forced.

### Good

```python
import bcrypt
hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt(rounds=12))
```

**bcrypt, scrypt, or Argon2** — designed to be slow, with salt, with adjustable cost.

When users log in: hash the submitted password with the stored salt; compare:

```python
bcrypt.checkpw(submitted_password.encode(), stored_hash)
```

Never compare hashes with `==` (timing attacks); use `bcrypt.checkpw` or equivalent constant-time compare.

## 8. Sensitive data exposure

Don't:
- Log sensitive data (passwords, tokens, credit cards, PII).
- Store payment data unless absolutely necessary (use Stripe, etc.).
- Return more data than the API needs (avoid `SELECT *`).
- Cache user-specific responses in shared caches (set `Cache-Control: private`).

Do:
- Encrypt sensitive data at rest (databases support this; cloud KMS for keys).
- Encrypt in transit (HTTPS everywhere).
- Minimize data collected and retained.

## 9. Dependency vulnerabilities

Your code depends on hundreds of libraries; libraries depend on libraries. Vulnerabilities propagate.

### Defenses

- **Use Dependabot, Snyk, GitHub security alerts** to be notified of vulnerable deps.
- **Update regularly**. Most exploits hit known-vulnerable versions, not zero-days.
- **Lock dependency versions** (lockfiles) for reproducible builds.
- **Audit your supply chain** for high-stakes systems (signed packages, restricted registries).

The Log4j vulnerability (2021) was a wake-up call: a single dependency, used everywhere, exposed millions of systems. Stay current.

## 10. Have I Been Pwned

When user credentials leak from other sites, attackers try the same email/password combos on yours (**credential stuffing**).

**Defenses**:
- **Strong password policies**.
- **MFA** wherever possible.
- **Block known-breached passwords**: integrate with [Have I Been Pwned](https://haveibeenpwned.com)'s API. If a user tries to register with a password that's appeared in a breach, reject it.
- **Rate-limit** login attempts.
- **Alert on suspicious patterns** (many failed logins, logins from new IPs).

## The blacklist vs whitelist principle

Throughout these defenses: prefer **allowlisting** (whitelisting) over **denylisting**.

- Blacklist: list known-bad things. New bad things slip through.
- Whitelist: list known-good things. Reject everything else.

For SSRF: whitelist allowed hosts. For input validation: whitelist allowed characters. For CORS: whitelist allowed origins.

Blacklist when you have no choice; allowlist when you can.

## Summary table

| Vulnerability | Defense |
|---|---|
| SQL injection | Parameterized queries / ORMs |
| Reflected/Stored XSS | Auto-escape on output + CSP + HttpOnly cookies |
| CSRF | SameSite cookies + CSRF tokens |
| SSRF | Allowlist destinations + block private IPs |
| Command injection | No shells; use language APIs with separate args |
| Broken access control | Verify ownership in every query; default-deny |
| Weak password storage | bcrypt/scrypt/Argon2 |
| Sensitive data exposure | Encrypt at rest + in transit; minimize collection |
| Vulnerable dependencies | Dependabot + regular updates |
| Credential stuffing | MFA + Have I Been Pwned + rate limiting |

Next: DDoS protection.
