CORS - Basic Interview Questions and Answers

1. What is CORS?

CORS stands for **Cross-Origin Resource Sharing**. It is a browser security mechanism that allows a frontend application to access resources from a backend server running on a different origin.

**Example:** A React application running on port 3000 accessing an API running on port 5000.

2. What is the full form of CORS?

The full form of CORS is **Cross-Origin Resource Sharing**. It is used to control communication between applications running on different origins.

3. Why do we use CORS?

We use CORS to allow or restrict cross-origin requests. It helps protect users by preventing unauthorized websites from reading responses from other servers through their browsers.

4. Is CORS a frontend or backend concept?

CORS is mainly configured on the backend, but it is enforced by the browser. The backend sends specific HTTP headers to tell the browser which origins are allowed.

5. What is an origin?

An origin is the combination of three components:

1. Protocol
2. Domain name
3. Port number

**Example:** `http://localhost:3000`

- Protocol: `http`
- Domain: `localhost`
- Port: `3000`

6. What are the three components of an origin?

The three components are:

1. **Protocol** - HTTP or HTTPS
2. **Domain** - localhost or example.com
3. **Port** - 3000, 5000, or 8080

If any one of these components changes, the origin becomes different.

7. What is a cross-origin request?

A cross-origin request happens when a web application sends a request to a server running on a different origin.

**Example:** A React frontend on `localhost:3000` sends an API request to `localhost:5000`.

8. What is the Same-Origin Policy (SOP)?

Same-Origin Policy is a browser security rule that restricts a website from accessing resources belonging to a different origin. CORS provides a controlled way for servers to allow such access.

9. What is the difference between CORS and SOP?

SOP is a browser security policy that restricts cross-origin access. CORS is a mechanism that allows servers to grant permission for specific cross-origin requests.

10. Does CORS work in browsers?

Yes, CORS is enforced by web browsers. When a frontend sends a cross-origin request, the browser checks the CORS response headers before allowing JavaScript to access the response.
