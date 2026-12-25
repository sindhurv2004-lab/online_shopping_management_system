# Online Shopping Management System

A Java web application (Servlets + JSP) built as a Maven WAR project.
All four course phases are implemented in this one project. Data is kept in memory, so no database is needed.

## Phase mapping

| Phase | Course content | Where it lives in this project |
|------|----------------|--------------------------------|
| 1 | User entity, class structure, constructors, basic validation | `model/User`, `model/Product`, `model/Cart`, `util/ValidationUtil` |
| 2 | Packages, interface for user operations, exception handling | `com.shop.service.UserService` (interface) + `UserServiceImpl`, `exception/` package, packages `dao`, `service`, `servlet`, `filter`, `util` |
| 3 | HTML/CSS forms, JavaScript validation, JSON data format | `register.html`, `login.html`, `css/style.css`, `js/validation.js`, `servlet/ProductApiServlet` and `SessionApiServlet` (JSON) |
| 4 | Servlets (GET/POST), server-side validation, HttpSession, JSP dashboard, access restriction, logout, deploy | `RegisterServlet`, `LoginServlet`, `LogoutServlet`, `DashboardServlet`, `CartServlet`, `filter/AuthFilter`, `WEB-INF/views/*.jsp` |

Shopping features: product catalogue, session-based cart, and checkout that reduces stock and records the order.

## Project layout

```
online-shopping-system/
├── pom.xml                       Maven build (packaging = war)
└── src/main/
    ├── java/com/shop/
    │   ├── model/                User, Product, Cart, CartItem, Order
    │   ├── exception/            ValidationException, DataAccessException
    │   ├── util/                 PasswordUtil, ValidationUtil, JsonUtil
    │   ├── dao/                  UserDao, ProductDao, OrderDao (in-memory stores)
    │   ├── service/              UserService (interface), UserServiceImpl
    │   ├── servlet/              Register, Login, Logout, Dashboard, Cart, ProductApi, SessionApi
    │   └── filter/               AuthFilter
    └── webapp/
        ├── index.html, login.html, register.html
        ├── css/style.css, js/validation.js
        └── WEB-INF/views/        dashboard.jsp, cart.jsp (not directly accessible)
```

## Step 1 - Install the prerequisites

| Software | Version | Notes |
|---------|---------|-------|
| JDK | 17 or newer | `java -version` should show 17+ |
| Apache Maven | 3.8+ | `mvn -version` |
| Apache Tomcat | **10.1.x** | Tomcat 10.1 uses the `jakarta.*` namespace used by this project. Do not use Tomcat 9. |

No database server is required.

## Step 2 - Build the WAR with Maven

From the project folder (the one containing `pom.xml`):

```bash
mvn clean package
```

On success you get `target/online-shopping.war`. The first build downloads the dependencies and can take a minute.

## Step 3 - Deploy to Tomcat 10.1

**Option A - copy the WAR (simplest)**

1. Stop Tomcat if it is running.
2. Copy `target/online-shopping.war` into Tomcat's `webapps` folder:
   - Windows: `C:\apache-tomcat-10.1.x\webapps\`
   - Linux/macOS: `/opt/tomcat/webapps/`
3. Start Tomcat:
   - Windows: run `bin\startup.bat`
   - Linux/macOS: run `bin/startup.sh`
4. Tomcat unpacks the WAR automatically. Watch `logs/catalina.out` (Linux/macOS) or the console window (Windows) for errors.

**Option B - Tomcat Manager**

Add a user with the `manager-gui` role in `conf/tomcat-users.xml`, restart Tomcat, open `http://localhost:8080/manager/html`, and use **WAR file to deploy** to upload `online-shopping.war`.

**Option C - IntelliJ IDEA / Eclipse**

Import the folder as a Maven project, add Tomcat 10.1 as a server, set the deployment to the `online-shopping:war exploded` artifact, and run.

## Step 4 - Use the application

Open the app in your browser:

```
http://localhost:8080/online-shopping/
```

The context path (`/online-shopping`) comes from the WAR file name. Run through this flow:

1. **Register** at `/online-shopping/register.html`. Try an invalid username or mismatched passwords to see both browser-side (JavaScript) and server-side validation messages.
2. **Log in** at `/online-shopping/login.html`.
3. **Shop** on the dashboard (`/online-shopping/dashboard`). Add products to the cart.
4. **Cart** (`/online-shopping/cart`): remove items or place the order. Stock is reduced for the products you bought.
5. **Restriction check:** open `/online-shopping/dashboard` in a private window while logged out. You are sent back to the login page.
6. **Logout** ends the session.

JSON endpoints (Phase 3):

- `http://localhost:8080/online-shopping/api/products` returns the catalogue as JSON. No login needed.
- `http://localhost:8080/online-shopping/api/session` returns the logged-in user as JSON (needs login).

## Data storage

Users, products, and orders are stored in memory, inside the static lists in `dao/UserDao`, `dao/ProductDao`, and `dao/OrderDao`. The six sample products are added when the application starts.

Restarting Tomcat or redeploying the WAR clears all registered users and orders and resets the stock to the starting values.

## Troubleshooting

| Symptom | Likely cause and fix |
|--------|-----------------------|
| `404 Not Found` | Wrong URL. Use `/online-shopping/...` and check that the WAR was deployed (look for the `online-shopping` folder in `webapps`). |
| JSP shows `The absolute uri ... jakarta.tags.core` | JSTL is missing. Check that the two JSTL dependencies are in `pom.xml` and run `mvn clean package` again. |
| Tomcat does not start the app | Check Tomcat is version 10.1.x. Tomcat 9 cannot run this code. |
| Port 8080 already in use | Change the port in `conf/server.xml` (`Connector port="8080"`). |

## Security note

Passwords are hashed with SHA-256 for simplicity. For a real shop, use BCrypt or Argon2 (for example, the `jbcrypt` library) with a per-user salt, and use HTTPS. Because data is kept in memory, this project is for learning and demonstration only.
