# Troubleshooting

This guide covers troubleshooting for Azure DevOps Server 2022.2 (on-premises). Only Personal Access Token (PAT) authentication is supported.

To help you troubleshoot and debug issues, try adding the `LOG_LEVEL` to your `mcp.json`

Example

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "mcp-server-azuredevops",
      "args": [],
      "env": {
        "ADO_SERVER_URL": "https://ado.company.internal/tfs/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here",
        "LOG_LEVEL": "debug"
      }
    }
  }
}
```

## Common MCP Issues

1. **Clearing VS Code Cache**
   If you encounter issues with stale configurations, reload the VS Code window:
   - Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS).
   - Select `Developer: Reload Window`.

   If the issue persists, you can take a more aggressive approach by clearing the following folders:
   - `%APPDATA%\Code\Cache`
   - `%APPDATA%\Code\CachedData`
   - `%APPDATA%\Code\User\workspaceStorage`
   - `%APPDATA%\Code\logs`

   Clear Node Modules Cache
   - `npm cache clean --force`

2. **Server Not Showing Up in Agent Mode**
   Ensure that the `mcp.json` file is correctly configured and includes the appropriate server definitions. Restart your MCP server and reload the VS Code window.

3. **Tools Not Loading in Agent Mode**
   If tools do not appear, click "Add Context" in Agent Mode and ensure all tools starting with `ado_` are selected.

4. **Too Many Tools Selected (Over 128 Limit)**
   Some tools have a default maximum limit of 128 tools. If you exceed this limit, ensure you do not have multiple MCP Servers running. Check both your project's `mcp.json` and your VS Code `settings.json` to confirm that the MCP Server is configured in only one location -- not both.

   You can also use [Domains](../README.md?tab=readme-ov-file#-using-domains) as a way to limit the number of tools you load for the Azure DevOps MCP Server.

## Project-Specific Issues

1. **npm Authentication Issues for Remote Access**
   If you encounter authentication errors:
   - Verify your npm configuration:

     ```pwsh
     npm config get registry
     ```

     It should point to: `https://registry.npmjs.org/`

2. **Dependency Installation Errors**
   If `npm install` fails, verify that you are using Node.js version 20 or higher. You can check your Node.js version with:

   ```pwsh
   node -v
   ```

## Authentication Issues

Azure DevOps Server 2022.2 uses Personal Access Tokens (PATs) for authentication. The PAT and server URL are provided via environment variables in the `mcp.json` configuration.

### PAT Configuration

Configure the MCP server by setting `ADO_SERVER_URL` and `ADO_PAT` in your `.vscode/mcp.json`:

```json
{
  "servers": {
    "ado": {
      "type": "stdio",
      "command": "mcp-server-azuredevops",
      "args": [],
      "env": {
        "ADO_SERVER_URL": "https://ado.company.internal/tfs/DefaultCollection",
        "ADO_PAT": "your-personal-access-token-here"
      }
    }
  }
}
```

### PAT Token Issues

1. **Token Expired**

   PATs have an expiration date. If you start seeing `401 Unauthorized` errors that previously worked, your token may have expired.

   **Solution:** Generate a new PAT from your Azure DevOps Server instance at `https://<your-server>/_usersSettings/tokens` and update the `ADO_PAT` value in your `mcp.json`.

2. **Insufficient Token Scopes**

   If certain operations fail with `403 Forbidden` while others succeed, your PAT may not have the required scopes.

   **Solution:** When creating a PAT, ensure it has the necessary scopes for the operations you intend to perform (e.g., Code Read & Write, Work Items Read & Write, Build Read, etc.). For full functionality, consider granting "Full access", or select specific scopes as needed.

3. **Token Not Set or Incorrect**

   ```
   Error: TF400813: The user is not authorized to access this resource.
   ```

   **Solution:** Verify that `ADO_PAT` is set correctly in your `mcp.json` and that the token value has been copied in full without leading or trailing whitespace.

## Connectivity Issues

### Server Unreachable

1. **Cannot Connect to Azure DevOps Server**

   ```
   Error: getaddrinfo ENOTFOUND ado.company.internal
   ```

   **Cause:** The server hostname cannot be resolved, or the server is not reachable from your network.

   **Solution:**
   - Verify the hostname resolves correctly: `nslookup ado.company.internal`
   - Confirm the server is reachable: `curl -I https://ado.company.internal/tfs/DefaultCollection`
   - If you are on VPN, ensure the VPN is connected and routing traffic to the on-premises network
   - Check that the port (typically 443 for HTTPS or 8080 for HTTP) is not blocked

2. **Incorrect Collection URL**

   **Cause:** The `ADO_SERVER_URL` does not point to a valid collection.

   **Solution:** The URL must include the full path to the collection, for example:
   - `https://ado.company.internal/tfs/DefaultCollection`
   - `https://ado.company.internal:8080/tfs/MyCollection`

   You can verify available collections by navigating to `https://<your-server>/tfs` in a browser.

### SSL/TLS Certificate Issues

1. **Self-Signed or Internal CA Certificate Errors**

   ```
   Error: unable to verify the first certificate
   ```

   or

   ```
   Error: self-signed certificate in certificate chain
   ```

   **Cause:** Azure DevOps Server is using an SSL certificate signed by an internal Certificate Authority (CA) that is not trusted by Node.js.

   **Solution:**
   - **Option A (Recommended):** Add your internal CA certificate to Node.js by setting the `NODE_EXTRA_CA_CERTS` environment variable in your `mcp.json`:

     ```json
     {
       "servers": {
         "ado": {
           "type": "stdio",
           "command": "mcp-server-azuredevops",
           "args": [],
           "env": {
             "ADO_SERVER_URL": "https://ado.company.internal/tfs/DefaultCollection",
             "ADO_PAT": "your-personal-access-token-here",
             "NODE_EXTRA_CA_CERTS": "/path/to/internal-ca-bundle.pem"
           }
         }
       }
     }
     ```

   - **Option B (Not recommended for production):** Disable TLS verification by setting `NODE_TLS_REJECT_UNAUTHORIZED=0` in the environment. This is insecure and should only be used for testing.

2. **TLS Version Mismatch**

   **Cause:** The server may require a specific TLS version that differs from the Node.js default.

   **Solution:** Check with your server administrator which TLS versions are supported. Ensure your Node.js version supports the required TLS version.

### Firewall and Proxy Issues

1. **Connection Timeout Behind a Proxy**

   **Cause:** Your network requires an HTTP proxy to reach the Azure DevOps Server.

   **Solution:** Set the proxy environment variables in your `mcp.json`:

   ```json
   {
     "servers": {
       "ado": {
         "type": "stdio",
         "command": "mcp-server-azuredevops",
         "args": [],
         "env": {
           "ADO_SERVER_URL": "https://ado.company.internal/tfs/DefaultCollection",
           "ADO_PAT": "your-personal-access-token-here",
           "HTTPS_PROXY": "http://proxy.company.internal:8080",
           "NO_PROXY": "localhost,127.0.0.1"
         }
       }
     }
   }
   ```

2. **Firewall Blocking Connections**

   **Cause:** A firewall is preventing the MCP server process from connecting to the Azure DevOps Server.

   **Solution:**
   - Ensure the Azure DevOps Server hostname and port are allowed through any local or network firewalls
   - If running on a developer workstation, check that endpoint protection software is not blocking outbound connections from the Node.js process

## Common Errors

1. **API Location Not Found**

   ```
   Error fetching projects: Failed to find api location for area: Location id: e81700f7-3be2-46de-8624-2eb35882fcaa
   ```

   **Cause:** This occurs when the Azure DevOps Server URL is incorrect or the server is unreachable.

   **Solution:** Verify that:
   - The `ADO_SERVER_URL` is the full collection URL (e.g., `https://ado.company.internal/tfs/DefaultCollection`)
   - The server is reachable from your network
   - You have access to the collection

2. **401 Unauthorized**

   ```
   Error: TF400813: The user is not authorized to access this resource.
   ```

   **Cause:** The PAT is invalid, expired, or does not have access to the target collection.

   **Solution:**
   - Generate a new PAT and update `ADO_PAT` in your `mcp.json`
   - Confirm the PAT was created for the correct collection
   - Verify the user account associated with the PAT has permissions on the target project

3. **Connection Refused**

   ```
   Error: connect ECONNREFUSED 10.0.0.50:443
   ```

   **Cause:** The server is down, the port is wrong, or a firewall is blocking the connection.

   **Solution:**
   - Confirm the server is running and accessible from your machine
   - Check that `ADO_SERVER_URL` uses the correct port
   - Verify firewall rules allow traffic to the server
