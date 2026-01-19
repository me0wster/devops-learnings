# Module 02: HTTP, HTTPS, SSL, TLS

**Difficulty:** Beginner

## Purpose

- Learn how to generate a self-signed certificate
- Learn how to use an existing Certificate Authority (CA) to create a valid certificate

## Resources

### Internal Resources

- [101 - Let's Build Some Trust](https://i.adaptavist.com/display/~pdaugavietis/101+-+Let%27s+Build+Some+Trust)
- [102 - Let's Build Some Trust - Private CAs](https://i.adaptavist.com/display/~pdaugavietis/102+-+Let%27s+Build+Some+Trust+-+Private+CAs)
- [103 - Let's Build Some Trust - Public CAs](https://i.adaptavist.com/display/~pdaugavietis/103+-+Let%27s+Build+Some+Trust+-+Public+CAs)
- [104 - Let's Build Some Trust - Application](https://i.adaptavist.com/display/~pdaugavietis/104+-+Let%27s+Build+Some+Trust+-+Application)
- [201 - Let's Build Some Trust - Docker](https://i.adaptavist.com/display/~pdaugavietis/201+-+Let%27s+Build+Some+Trust+-+Docker)

### External Resources

- [LinuxServer SWAG](https://github.com/linuxserver/docker-swag) - Secure Web Application Gateway

## Tasks

### Task 1: Self-Signed Certificate

Create a self-signed certificate using the following steps:

#### 1.1 Create a Private Certificate Authority (CA)

```bash
# Generate CA private key
openssl genrsa -out ca.key 4096

# Generate CA certificate
openssl req -new -x509 -days 365 -key ca.key -out ca.crt
```

#### 1.2 Create a Certificate Signing Request (CSR)

```bash
# Generate server private key
openssl genrsa -out server.key 2048

# Generate CSR
openssl req -new -key server.key -out server.csr
```

#### 1.3 Sign the CSR using the Private CA

```bash
openssl x509 -req -days 365 -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt
```

#### 1.4 Install the Server Certificate

Install the server certificate and private key into the web server (e.g., Apache/nginx).

#### 1.5 Verify Access

Access the application using `https://application.example.com`

### Task 2: LetsEncrypt Certificate

Access the same application using a certificate issued by LetsEncrypt.

#### 2.1 SSL Version Control

- Allow users to access the application using SSLv3
- Then disallow SSLv3 access

#### 2.2 Enforce TLS 1.3

Configure the web server to enforce TLS 1.3 only.

```nginx
# Example nginx configuration
ssl_protocols TLSv1.3;
ssl_prefer_server_ciphers off;
```

## Success Criteria

- [ ] Self-signed certificate created using private CA
- [ ] Web server configured with SSL certificate
- [ ] Application accessible via HTTPS
- [ ] LetsEncrypt certificate implemented
- [ ] SSLv3 can be enabled/disabled
- [ ] TLS 1.3 enforcement configured
