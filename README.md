# 🔒 Firewall and Network Requirements  
**Client Configuration Document**

## 1. Introduction  
To ensure the proper functioning of the **[Your Application Name]** platform, access to specific domains, IP addresses, and ports must be allowed from the client’s corporate network.  

This document outlines the minimum firewall and/or proxy configurations required.  

---

## 2. Required URLs and Domains  

Allow **HTTPS traffic (port 443)** to the following domains:  

- `app.company.com` → Application frontend  
- `api.company.com` → Main API services  
- `auth.company.com` → Authentication and login (Microsoft/Azure AD, Google, etc.)  
- `storage.blob.core.windows.net` → File storage (Azure Blob Storage)  
- `*.microsoftonline.com` → Microsoft Entra ID authentication services (if applicable)  
- `*.graph.microsoft.com` → Microsoft Graph API (if applicable)  

👉 Note: Replace or adjust according to your actual endpoints.  

---

## 3. Required Ports  

- **TCP 443 (HTTPS)**: main application traffic  
- **TCP 80 (HTTP)**: optional, only for automatic redirections to HTTPS  
- **[Optional]**: If your application uses WebSockets, specify the port (e.g., 443 with `wss://`)  

---

## 4. Authentication and Sessions  

If using **Microsoft Entra ID (Azure AD)** or **OAuth2**, ensure the following are not blocked:  

- `login.microsoftonline.com`  
- `securetoken.googleapis.com` (if using Google login)  

---

## 5. File Uploads and Downloads  

For file operations, allow access to:  

- **Azure Blob Storage**: `https://<youraccount>.blob.core.windows.net`  
- **Amazon S3** (if applicable): `https://<bucket>.s3.amazonaws.com`  

---

## 6. IP Whitelist (Optional)  

For clients with strict outbound policies, whitelisting backend server IPs may be required:  

- `XX.XX.XX.XX/32` → Main API  
- `YY.YY.YY.YY/32` → Load balancer  
- `ZZ.ZZ.ZZ.ZZ/32` → Storage  

*(It is recommended to whitelist by domain whenever possible, as IP addresses may change.)*  

---

## 7. Final Considerations  

- Keep firewall rules updated according to official technical communications.  
- Allow TLS 1.2 and TLS 1.3 certificates for secure connections.  
- Avoid deep HTTPS inspection (SSL inspection) on critical authentication URLs, as it may break secure communication.  

---

## 8. Support Contact  

For any issues, please contact:  
- **Technical Support**: support@company.com  
- **Phone**: +1 (XXX) XXX-XXXX  
- **Hours**: Monday to Friday, 8:00–18:00 (GMT-5)  

---

📄 **Document Version**: 1.0  
📅 **Date**: [dd/mm/yyyy]  
