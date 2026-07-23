# kinghost-java-root-workaround
Workaround for running Java (Tomcat 10) applications on KingHost shared hosting with friendly URLs. Solves ROOT context servlet routing issues using a dual-application architecture (ROOT + context application) and Apache .htaccess URL rewriting.

🇧🇷 **Portuguese version:** [README.pt-BR.md](README.pt-BR.md)

---

## Overview

This repository documents a workaround for a routing limitation found when deploying Java web applications on **KingHost Shared Java Hosting**.

The issue occurs when deploying a web application as the **ROOT** context. While static resources and JSP pages are served correctly, servlet mappings such as `/home` or `/contact` may return **HTTP 404**, even though the exact same application works perfectly when deployed under a named context (for example, `/site`).

This repository explains the investigation, the root cause, and the solution adopted.

---

# Environment

- Java 17
- Apache Tomcat 10
- Jakarta EE 10
- Maven
- WAR Packaging
- KingHost Shared Java Hosting

---

# The Problem

The application was deployed as:

```
ROOT.war
```

Accessing the root URL worked:

```
https://example.com/
```

However, every servlet-mapped route failed:

```
https://example.com/home
https://example.com/about
https://example.com/contact
```

Result:

```
HTTP 404
```

No servlet logs were generated, indicating that the requests never reached the application controller.

---

# Investigation

The following tests were performed:

- ✅ Annotation-based servlet mapping (`@WebServlet`)
- ✅ XML servlet mapping (`web.xml`)
- ✅ Standalone test servlet
- ✅ Single front controller
- ✅ Context path set to `/`
- ✅ ROOT.war deployment
- ✅ Welcome file configuration
- ✅ JSP forwarding
- ✅ Context configuration (`context.xml`)

Everything behaved exactly the same.

---

# Discovery

Deploying the exact same application under a named context:

```
/site
```

worked perfectly.

Example:

```
https://example.com/site/home
```

This proved that:

- the WAR was correct
- servlet mappings were correct
- Tomcat was working correctly
- the application itself had no routing issues

The problem was related only to the **ROOT deployment** in the shared hosting environment.

---

# KingHost Response

KingHost confirmed that their Shared Java Hosting environment has global routing policies and that the behavior of the ROOT context cannot be modified.

Their recommendation was to use Apache `.htaccess` rewrite rules.

---

# Solution

Instead of deploying only one application, two applications were created.

## Application 1

```
ROOT
```

Responsibilities:

- Domain entry point
- Apache `.htaccess`
- Initial forwarding

---

## Application 2

```
/site
```

Contains:

- Servlets
- JSP pages
- CSS
- JavaScript
- Images
- Business logic

---

# URL Rewrite

Example `.htaccess`:

```apache
RewriteEngine On

RewriteRule ^$ /site/home [L,QSA]

RewriteRule ^home/?$ /site/home [L,QSA]
RewriteRule ^about/?$ /site/about [L,QSA]
RewriteRule ^pups/?$ /site/pups [L,QSA]
RewriteRule ^services/?$ /site/services [L,QSA]
RewriteRule ^gallery/?$ /site/gallery [L,QSA]
RewriteRule ^depoiments/?$ /site/depoiments [L,QSA]
RewriteRule ^contact/?$ /site/contact [L,QSA]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
```

This keeps friendly URLs while internally routing requests to the application context.

---

# Important Note

Do **not** generate links using the application context.

Avoid:

```jsp
${pageContext.request.contextPath}/home
```

or

```java
response.sendRedirect(request.getContextPath() + "/home");
```

Instead, use:

```html
<a href="/home">Home</a>
```

or

```java
response.sendRedirect("/home");
```

This allows Apache to rewrite requests correctly without exposing the application context.

---

# Final Result

Users access:

```
https://example.com/
https://example.com/home
https://example.com/contact
https://example.com/gallery
```

while the application actually runs internally at:

```
/site
```

The context name is completely hidden from visitors.

---

# Architecture

```
                 Browser
                    │
                    ▼
          https://example.com/home
                    │
                    ▼
            Apache (.htaccess)
                    │
        Rewrite → /site/home
                    │
                    ▼
          Tomcat Application
             Context: /site
                    │
                    ▼
          ControllerServlet
                    │
                    ▼
              JSP / Business Logic
```

---

# Lessons Learned

- The application was never the problem.
- Servlet mappings were correctly configured.
- The limitation exists only when deploying as ROOT on KingHost Shared Java Hosting.
- A dual-application architecture combined with Apache URL rewriting provides a clean and reliable workaround.

---

# Contributing

Contributions, improvements, and reports from developers using KingHost or similar shared Java hosting environments are welcome.

Feel free to open an Issue or submit a Pull Request.

---

# License

This project is released under the MIT License.
