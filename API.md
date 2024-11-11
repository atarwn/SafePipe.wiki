## SafePipe API Documentation

### Overview
The SafePipe API is designed to facilitate secure communication between the SafePipe browser and server. Each version providing different methods for interacting with the server. The API leverages elliptic curve cryptography (ECDH) for secure key exchange and AES for encryption of communication. It also uses a custom protocol for client-server requests, offering a lightweight and secure way to transmit data.

---

### SafePipe API v1

Version 1 of the SafePipe API is based on a traditional URL pattern where clients send GET requests to specific pages on the server. The communication follows a simple format of:

```
{host}:{port}/{page}
```

#### Example Request:
```
123.45.67.89:56789/index
```

In this request:
- `123.45.67.89` is the server's host address.
- `56789` is the port on which the server is listening.
- `/index` is the page being requested from the server.

The server responds with encrypted content that is decrypted by the client, ensuring secure transmission of data.

---

### SafePipe API v2
> Work in progress

Version 2 of the SafePipe API introduces a custom command-based request structure. It enhances the flexibility of interaction by allowing both GET and POST commands, as well as encrypted data exchange between the client and server.

The request format for v2 is:

```
{host}:{port}|{command}|{data}
```

#### Example Requests:
- For a GET request:
  ```
  123.45.67.89:56789|GET|index
  ```

- For a POST request with data:
  ```
  123.45.67.89:56789|POST|message=Hello, World!;auth=[Alice,kitty1342]
  ```

**Explanation:**
- `{host}:{port}` specifies the server address and port number.
- `{command}` indicates the HTTP-like method (`GET`, `POST`).
- `{data}` contains the data to be sent with the request. For GET requests, this will typically be the page name. For POST requests, this can include parameters like `message`, `auth`, etc.

This new approach allows for more detailed and custom requests, enabling a wider range of interactions with the API.