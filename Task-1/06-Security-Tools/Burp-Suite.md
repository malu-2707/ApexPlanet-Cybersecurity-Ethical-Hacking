# Burp Suite – Web Application Security Testing

## 1. Technical Subject

Burp Suite

## 2. Fundamental Description

Burp Suite is a web application security testing platform developed by PortSwigger.

It is used to inspect, intercept and analyze HTTP/HTTPS requests and responses between a browser and a web server.

Security professionals use it to identify web application vulnerabilities and test application security.

## 3. Core Principles

**1. Proxy**

- Intercepts communication between the browser and web server.
- Allows users to inspect HTTP requests and responses.
- Supports modifying requests before forwarding them.

**2. Repeater**

- Sends modified requests multiple times.
- Helps compare server responses.
- Useful for testing application behavior.

**3. Intruder**

- Automates customized requests.
- Tests input handling using different payloads.
- Useful for authorized security testing.

**4. Decoder**

- Encodes and decodes data.
- Supports URL, HTML, Base64 and other formats.

**5. Comparer**

- Compares two requests or responses.
- Highlights differences in data.

**6. Common Security Testing Areas**

- SQL injection.
- Cross-Site Scripting (XSS).
- Authentication weaknesses.
- Session management issues.
- Access control problems.

## 4. Practical Application

Use Burp Suite Community Edition with your own local test application, such as OWASP Juice Shop or DVWA.

**1. Open Burp Suite**

```bash
burpsuite
```

**2. Configure Browser Proxy**

- Open Burp Suite.
- Select Proxy → Proxy Settings.
- Use the default proxy listener: `127.0.0.1:8080`.
- Configure your browser to use this proxy.

**3. Intercept HTTP Requests**

- Open your local test application in the browser.
- Enable Intercept in Burp Suite.
- Perform an action in the application.
- Inspect the intercepted request.

**4. Analyze Requests**

Check:

- Request method (GET or POST).
- URL and parameters.
- HTTP headers.
- Cookies and session information.
- Server response and status code.

**5. Use Repeater**

- Right-click an intercepted request.
- Select Send to Repeater.
- Modify a test parameter.
- Click Send.
- Compare the server responses.

**6. Save Testing Evidence**

Record relevant request and response details and take screenshots for your security testing report.

Perform testing only on applications you own or have explicit permission to assess.

