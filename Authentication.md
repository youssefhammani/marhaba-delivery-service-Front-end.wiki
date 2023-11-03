## **_Authentication_**

### User Authentication and Security

User authentication is a critical component of the **`Marhaba Delivery Service`** Application, ensuring secure access to user accounts and delivery services. Here's how authentication is implemented:

**User Registration :**

- Users can create accounts by providing their name, email, and password. Client-side validation ensures data accuracy. When a user registers, their information is securely stored in the database.

**User Login :**

- Registered users can securely log in using their email and password. The backend verifies the provided credentials and, upon successful authentication, issues a JSON Web Token (JWT) to the user.

**JWT Tokens :**

- JWT tokens are used to authenticate users for subsequent requests. These tokens are securely stored on the client-side and sent with each request to the server for validation. This mechanism ensures that only authenticated users can access protected routes.

**Password Reset :**

- In case users forget their passwords, a password reset feature is available. Users can initiate the process by providing their email address. The backend generates a secure password reset link and sends it to the user via email.

**User Logout :**

- Users can securely log out by simply clicking a logout button. This action clears the JWT token from the client-side, effectively ending the user's session.

**Security Measures :**

- The application incorporates robust security measures, including input validation, protection against common web vulnerabilities such as Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF), and adherence to best practices in secure coding.