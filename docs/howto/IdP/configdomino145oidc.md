# Configure Domino REST API to use Domino 14.5 as an OIDC provider

## About this task

This guide walks you through configuring HCL Domino 14.5 as an OIDC provider and setting up the Domino REST API to trust it on a single Domino server.

!!! warning "Important"

    All names in this guide, such as `company.com`, `Domino01/Company`, `my-app-client`, are only examples. You must replace them with your own.

<!--## What you are building-->

### Overview

One Domino 14.5 server plays two roles at once:

- **Token issuer (OIDC provider)**: it signs users in and hands out tokens. It's reached at its own host name, for example, `auth.company.com`.
- **Token consumer**: the Domino REST API receives API calls containing these tokens and determines whether to trust them.

**Runtime: how a token is obtained and used.**

```mermaid
sequenceDiagram
    participant C as Client app<br/>(browser / script)
    participant P as OIDC provider<br/>auth.company.com
    participant R as Domino REST API
    C->>P: 1. Sign in and request a token<br/>(client ID + secret, scope, audience)
    P-->>C: 2. Token (aud, scope)
    C->>R: 3. API call with Bearer token
    R->>P: 4. Check the token against providerUrl, scope, aud
```

<!--**Configuration: what trusts what.** Dotted arrows are configuration links, not traffic.-->
**Configuration: establishing trust relationships.**

!!! note

    The dotted arrows represent configuration links, not traffic. 

```mermaid
flowchart LR
    subgraph D["Domino 14.5 server  (Domino01/Company)"]
      T["Trusted OIDC provider entry<br/>(step 5, idpcat.nsf)"]
      P["OIDC provider site<br/>auth.company.com"]
      S["Placeholder site<br/>trustedsite.company.com"]
      R["Domino REST API<br/>keepconfig.d JSON (step 6)"]
    end
    T -. "trusts tokens issued by" .-> P
    T -. "lists this host name; Domino needs<br/>a mapped site to trust against" .-> S
    R -. "providerUrl, scope, aud<br/>point at" .-> P
```

Nothing is sent to the placeholder site at runtime. It exists so Domino has a regular site to anchor the trust defined in the trusted OIDC provider entry (step [5](#5-configure-a-trusted-oidc-provider)). An existing suitable site can take this role, see [Two Internet sites](#two-internet-sites) for details.

<!--## The pieces, in plain terms-->
### Understanding the terms

<!--This table separates the similar-sounding pieces. Each one is created exactly once. The **Stored in** column shows which Domino database holds it, which is where you create or find it.-->
The table distinguishes between similar-sounding components. Each component is created only once. The **Stored in** column identifies the Domino database where the component is created or stored.

| Component | Description | Stored in | In this guide | Referenced in |
| :--- | :--- | :--- | :--- | :--- |
| Server document | Your Domino server's configuration. Internet site documents must be enabled here. | `names.nsf` | Your server | [Before you begin](#before-you-begin) |
| OIDC provider site (Internet site document) | The host name where sign-in and token requests land | `names.nsf` | `auth.company.com`, the descriptive name of the OIDC provider site. | [1a](#1a-create-the-oidc-provider-internet-site-document), [3](#3-select-the-domino-oidc-provider-in-the-oidc-provider-internet-site-document) |
| OIDC placeholder site (Internet site document) | A regular web site on the same server that Domino trusts against. Create it only if you don't already have a suitable site. See [Two Internet sites](#two-internet-sites) for more information. | `names.nsf` | `trustedsite.company.com`, the descriptive name of the OIDC placeholder site. | [1b](#1b-create-the-oidc-placeholder-internet-site-document) |
| Domino OIDC provider | The token-issuing service, attached to the OIDC provider site. | `idpcat.nsf` | Provider on `auth.company.com` | [2](#2-create-the-domino-oidc-provider) |
| Registered OAuth client | The identity of *your application*, its ID, secret, and allowed audience and scope. | `idpcat.nsf` | `my-app-client` | [4](#4-register-an-oauth-client) |
| Trusted OIDC provider | Domino's own list entry saying *tokens from this issuer are acceptable*. | `idpcat.nsf` | Base URL `https://auth.company.com/auth/protocol/oidc` | [5](#5-configure-a-trusted-oidc-provider) |
| Domino REST API configuration | Specifies which issuer, scopes, and audience the REST API accepts. | JSON file in `keepconfig.d`<br><br>`keepconfig.d` isn't a Domino database, but a directory. Refer to the [Glossary](../../references/standards.md#keepconfigd) for more details. | `domino-oidc-idpcat` | [6](#6-configure-domino-rest-api) |

TLS certificates and configuration are in `certstore.nsf`. <!--Step 6 is restart and test.-->

## Before you begin

- Domino 14.5 installed.
- Domino REST API v1.1.4 or later installed.
- Internet site documents enabled in the Server document in the Domino Directory (`names.nsf`). For more information, see [Enable Internet sites on a server](https://help.hcl-software.com/domino/14.5.1/admin/inst_enablinginternetsitesonaserver_t.html?hl=enabling%2Cinternet%2Csites%2Cserver "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"}
- You have two host names that resolve to **this** Domino server, each covered by a usable TLS certificate in `certstore.nsf`: `auth.company.com` and `trustedsite.company.com` in this guide.

    If you already have a suitable Internet site, its host name replaces `trustedsite.company.com`. For more information, see [Two Internet sites](#two-internet-sites). A wildcard certificate such as `*.company.com` covers both.

### Two Internet sites

Domino needs two Internet site documents mapped to the same server. One is the *OIDC provider site*, and the other is the *OIDC placeholder site*, which is a site for Domino to trust against.

**You only need to create the *OIDC placeholder site* if you don't already have a suitable site**. An existing Internet site document can serve as the *OIDC placeholder site* if it satisfies **all** of the following conditions:

- It's mapped to this server.
- It has a host name that points to this server.
- It has a usable TLS certificate. See [Before you begin](#before-you-begin) for details.

If you already have one, skip <!--step 1b--> the step for creating *OIDC placeholder site* and use that site's host name wherever this guide uses `trustedsite.company.com` in step [5](#5-configure-a-trusted-oidc-provider). The *OIDC provider site* can't fill this role, so it's always needed in addition.

Give the sites descriptive names that show their roles.

| Parameter | OIDC Provider Site | OIDC Placeholder Site |
| :--- | :--- | :--- |
| Role | Where users sign in and tokens are issued | A regular web site on the same server for Domino to trust against. Skip if you already have a suitable site. |
| Host name | `auth.company.com` | `trustedsite.company.com` |
| Domino OIDC provider hostname field | `auth.company.com`<br><br>It's selected after the provider is created in step [3](#3-select-the-domino-oidc-provider-in-the-oidc-provider-internet-site-document). | `None` |

<!--### Values that must match (the cheat sheet)-->
### Matching configuration values

Most failures happen when values of these parameters don't match. Refer to the following table to make sure that those parameter values match.

!!! note

    The parameters in the table are highlighted by <span style="color: green; font-weight: bold;">green</span> boxes in the screenshots.

| Parameter | Set in | Must equal | Example |
| :--- | :--- | :--- | :--- |
| OIDC host name | step [1a](#1a-create-the-oidc-provider-internet-site-document): *Host names*<br><br>step [3](#3-select-the-domino-oidc-provider-in-the-oidc-provider-internet-site-document): *Domino OIDC provider hostname* | step [2](#2-create-the-domino-oidc-provider) *Internet site*<br><br>step [4](#4-register-an-oauth-client) *Domino OIDC provider*<br><br>step [5](#5-configure-a-trusted-oidc-provider) *Provider name* | `auth.company.com` |
| Provider base URL | step [5](#5-configure-a-trusted-oidc-provider): *Base URL* | step [6](#6-configure-domino-rest-api): `providerUrl` | `https://auth.company.com/auth/protocol/oidc` |
| Audience | step [4](#4-register-an-oauth-client): *Audience(s)* | step [6](#6-configure-domino-rest-api): `aud` | `some-audience` |
| Scope | step [4](#4-register-an-oauth-client): *Scope(s)* | step [6](#6-configure-domino-rest-api): `scope` must be a scope included in the token | `$DATA` |
| Placeholder site host name | step [1b](#1b-create-the-oidc-placeholder-internet-site-document): placeholder site or your existing suitable site | step [5](#5-configure-a-trusted-oidc-provider): *Host names or addresses mapped to this site* | `trustedsite.company.com` |

!!! info

    The audience can be any value, provided it is the **same** in the OAuth client and REST API JSON.

## Procedure

!!! tip "Annotated screenshot legend"

    - 🟥 red box: a value you set or choose. 
    - 🟩 green box: a value that must match another step. 
    - 🟧 orange box: a value you set later, after a step that follows.  
    - The numbers in the screenshots correspond to the rows in the table below each image.

### 1. Create the Internet site documents in the Domino Directory (names.nsf)
<!--
> **Order matters for the OIDC Provider Site.** The site and the Domino OIDC provider each need the other, so you cannot finish either one first:
> 1. **Step 1a:** create the OIDC Provider Site, leaving *Domino OIDC provider hostname* as `None` (the provider doesn't exist yet).
> 2. **Step 2a:** create the Domino OIDC provider, selecting the OIDC Provider Site.
> 3. **Step 2b:** go back and edit the OIDC Provider Site to select the provider.

**Where:** Domino Directory (`names.nsf`), Internet Site documents. The server's TLS certificates are in `certstore.nsf`.

**Why two sites, and when you can skip 1b:** see [Two Internet sites](#two-internet-sites) above.-->

#### 1a. Create the OIDC provider Internet site document
<!-- (`auth.company.com`): first pass-->
1. From the **Domino Administrator**, open the Domino Directory (`names.nsf`).
2. Go to **Configuration**&rarr;**Web**&rarr;**Internet Sites**, and select **Add Internet Site**&rarr;**Web**.
3. Select the **Basics** tab, and fill out the fields. Refer to the example values in the screenshot and table.

    ![Basics tab of the OIDC Provider Site](../../assets/images/step-1-annotated.png)

    | # | Field | Value to set |
    | :--- | :--- | :--- |
    | - | Descriptive name for this site | `OIDC Provider Site` or anything that shows the role |
    | 1 | Host names or addresses mapped to this site | `auth.company.com` |
    | 2 | Domino servers that host this site | Your server, for example `Domino01/Company` |
    | 3 | Domino OIDC provider hostname | Leave as `None` for now.<br><br>**You only set it to `auth.company.com` in step [3](#3-select-the-domino-oidc-provider-in-the-oidc-provider-internet-site-document)**.<br><br>The screenshot shows the finished result after completing step 3. |

    !!! info

        As shown in the example screenshot, the value of the **Use this web site to handle requests which cannot be mapped to any other web sites** field is set to **No**. <!--(only one site may be Yes).-->

4. Select the **Domino Web Engine** tab, and fill out the fields. Refer to the example values in the screenshot and table.

    ![Domino Web Engine tab of the OIDC Provider Site](../../assets/images/step-2-annotated.png)

    | # | Field | Example value |
    | :--- | :--- | :--- |
    | 1 | Session authentication | Single Server |
    | 2 | Force login on TLS | Yes |

5. Select the **Security** tab, and fill out the fields. Refer to the example values in the screenshot and table.

    ![Security tab of the OIDC Provider Site](../../assets/images/step-3-annotated.png)

    | # | Field | Example value |
    | :--- | :--- | :--- |
    | 1 | TCP Authentication&rarr;Anonymous | No |
    | 2 | TLS Authentication&rarr;Anonymous | No |
    | 3 | TLS Authentication&rarr;Name & password | Yes |

    !!! tip

        - Leave the value of the **Key file name** field under **TLS Options** to its default value of `keyfile.kyr`.
        - Under **TLS Authentication**, set **Client Certificate** to *No*, **Bearer token (JWT)** to *No*, and **Passkey (WebAuthn)** to *Yes*.
        - Under **TCP Authentication**, set **Name & password** to *No* and **Redirect TCP to TLS** to *Yes*.

6. Save and close the document.

<!--### 1b. OIDC Placeholder Site (`trustedsite.company.com`)-->
#### 1b. Create the OIDC placeholder Internet site document

!!! warning "Important"

    Only create this site document if you don't already have a suitable Internet site. See [Two Internet sites](#two-internet-sites) for details. Otherwise, skip this step and use your existing site's host name in step [5](#5-configure-a-trusted-oidc-provider).

1. From the Domino Administrator, open the Domino Directory (names.nsf).
2. Go to **Configuration**&rarr;**Web**&rarr;**Internet Sites**, and select **Add Internet Site**&rarr;**Web**.
3. Select the **Basics** tab, and fill out the relevant fields. Refer to the example values in the screenshot and table.

    ![Basics tab of the OIDC Placeholder Site](../../assets/images/step-4-annotated.png)

    | # | Field | Value to set |
    | :--- | :--- | :--- |
    | - | Descriptive name for this site | `OIDC Placeholder Site` |
    | 1 | Host names or addresses mapped to this site | A **different** host name for the same server (example `trustedsite.company.com`, plus an IP address such as `192.0.2.10` if you use one) |
    | 2 | Domino servers that host this site | Same server as [1a](#1a-create-the-oidc-provider-internet-site-document) |
    | 3 | Domino OIDC provider hostname | **Leave as `None`.** The example shows the field greyed out. |

4. Select the **Security** tab, and fill out the relevant fields. Refer to the example values in the screenshot and table.

    ![Security tab of the OIDC Placeholder Site](../../assets/images/step-5-annotated.png)

    | # | Field | Example value |
    | :--- | :--- | :--- |
    | 1 | TLS Authentication&rarr;Name & password | Yes |
    | 2 | TLS Authentication&rarr;Bearer token (JWT) | Yes<br><br>Note: This field has a value of **No** on the OIDC provider Internet site document. |

    !!! tip

        - Leave the value of the **Key file name** field under **TLS Options** to its default value of `keyfile.kyr`.
        - Under **TCP Authentication**, set **Anonymous** to *Yes* and **Redirect TCP to TLS** to *No*.
        - Under **TLS Authentication**, set **Anonymous** to *Yes*.

5. Save and close the document.

!!! tip "Quick check"

    The table highlights the key field value differences between the two Internet site documents.

    |Field|OIDC provider Internet site document|OIDC placeholder Internet site document|
    |:---|:---|:---|
    |Domino OIDC provider hostname|`auth.company.com`|`None`|
    |TCP Authentication&rarr;Anonymous|No|Yes|
    |TLS Authentication&rarr;Anonymous|No|Yes|
    |TLS Authentication&rarr;Bearer token (JWT)|No|Yes|
     
<!-- **Quick check:** the two sites differ in their host name, *Domino OIDC provider hostname* (`auth.company.com` vs. `None`), Anonymous (No on the OIDC Provider Site, Yes on the example placeholder) and *Bearer token (JWT)* (No vs. Yes).

<!--Domino reference: *Preparing the OIDC provider's Internet Site document* (Domino 14.5 documentation).-->

### 2. Create the Domino OIDC provider

1. Open the IdP Catalog application (`idpcat.nsf`).
2. Select the **Domino OIDC Provider** tab, and then click **Add Domino OIDC Provider** in the header.
3. Under **Basics**, fill out the relevant fields. Refer to the example values in the screenshot and the table.

    ![Domino OIDC Provider document](../../assets/images/step-6-annotated.png)

    | # | Field | Value to set |
    | :--- | :--- | :--- |
    | 1 | Internet site | `auth.company.com`<br><br>The OIDC provider site from step [1a](#1a-create-the-oidc-provider-internet-site-document). It can only be selected because you created the site first. |
    | 2 | Primary Domino server | Your server - for example `Domino01/Company` |
    | - | Domino servers | Your server |

4. Save and close the document.

### 3. Select the Domino OIDC provider in the OIDC provider Internet site document

This step updates the OIDC provider Internet site document to reference the Domino OIDC provider you just created, completing the link between them.

1. From the Domino Administrator, open the Domino Directory (names.nsf).
2. Go to **Configuration**&rarr;**Web**&rarr;**Internet Sites**, choose the OIDC provider Internet site document you created, and click **Edit Document**.
3. On the **Basics** tab, update the value of the **Domino OIDC provider hostname** field from `None` to `auth.company.com`.
4. Save the document.

<!--Domino reference: *Creating a Domino OIDC provider* (Domino 14.5 documentation).-->

<!--### 2b. Return to the OIDC Provider Site and select the provider

Now that the provider exists, reopen the **OIDC Provider Site** document from step 1a (`names.nsf`), edit it, and on the **Basics** tab set:

| Field | Value to set |
| :--- | :--- |
| Domino OIDC provider hostname | Change `None` to `auth.company.com` |

Save the document. This is the orange box (3) in the step 1a screenshot. Leave this field as `None` on the OIDC Placeholder Site.-->

### 4. Register an OAuth client

This step establishes a trusted relationship between your Domino server and an external application, enabling the application to use Domino for user authentication and API access authorization.

1. Open the IdP Catalog (`idpcat.nsf`).
2. Click the **Registered OAuth Clients** tab in the navigation, and then click **Add OAuth Client** in the header.
3. Fill out the fields under the **Basics** tab. Refer to the example values in the screenshot and the table.

    ![Registered OAuth Client document](../../assets/images/step-7-annotated.png)

    | # | Field | Value to set | Matches |
    | :--- | :--- | :--- | :--- |
    | 1 | Domino OIDC provider | `auth.company.com` | Steps [1a](#1a-create-the-oidc-provider-internet-site-document) / [2](#2-create-the-domino-oidc-provider) |
    | 2 | Name | Any descriptive name (example `my-app-client`) | - |
    | 3 | Client ID | Your client ID (example `my-app-client`) | Used by your app when requesting a token |
    | 4 | Authentication method | Client secret basic (example) | - |
    | 5 | Client secret | `<CLIENT_SECRET>` | Keep private; used by your app |
    | 6 | Redirect URI(s) | Your real login-flow destination (example `http://localhost:9080`) | - |
    | 7 | Audience(s) | `<AUDIENCE>` - It can be any value you choose, for example `some-audience`. | step [6](#6-configure-domino-rest-api) `aud` |
    | 8 | Scope(s) | `openid email $DATA` (example) | step [6](#6-configure-domino-rest-api) `scope` |

    !!! tip

        - For the **Scope**, `$DATA` lets the token access everything the user has rights to. Make sure to narrow it for per application access.
        - For the **Redirect URI**, use your actual login destination.

<!--Domino reference: *Registering a new OAuth client* (Domino 14.5 documentation).-->

### 5. Configure a trusted OIDC provider

This step allows Domino to accept tokens issued by the provider you just created.

<!--**Where:** IdP catalog (`idpcat.nsf`). Go to **OIDC** under **Trusted Identity Providers** and click **Add OIDC Provider**. This is the entry that tells Domino to accept tokens from the provider you just created.-->

1. Open the IdP Catalog (idpcat.nsf), and click the folder icon in the navigation to open the Workspace.
2. Click **OIDC** under **Trusted Identity Providers**, and then click **Add OIDC Provider**
3. In the OIDC Provider window, fill out the fields. Refer to the example values in the screenshot and the table.

    ![Trusted OIDC Provider document](../../assets/images/step-8-annotated.png)

    | # | Field | Value to set | Matches |
    | :--- | :--- | :--- | :--- |
    | 1 | Host names or addresses mapped to this site | Example: `trustedsite.company.com`<br><br>The OIDC placeholder site from step [1b](#1b-create-the-oidc-placeholder-internet-site-document), or your existing suitable site. The example lists the placeholder host here | step [1b](#1b-create-the-oidc-placeholder-internet-site-document) |
    | 2 | Provider name | `auth.company.com` | steps [1a](#1a-create-the-oidc-provider-internet-site-document)-[4](#4-register-an-oauth-client) |
    | 3 | Base URL | `https://auth.company.com/auth/protocol/oidc` | step [6](#6-configure-domino-rest-api) `providerUrl` |
    | 4 | Trusted root | The root CA that signed the provider's TLS certificate, for example `ISRG Root X1/Internet Security Research Group/US`.<br><br>**Make sure to select the correct value for the Trusted Root**. | - |

    !!! note

        - Select the correct value for the **Trusted Root**. If using the Domino Micro CA, you must add that cert to certstore's "Trusted Roots" area before being able to select it in this list. If the wrong root is selected, Domino can't trust the provider's TLS certificate and tokens from the provider are rejected, even when the token contents look correct.
        - The **Web Login using OIDC** section is for browser login and isn't needed for this setup unless you want browser login. It takes its own client ID, shown as `my-app-web-login`, separate from the client in step [4](#4-register-an-oauth-client).

<!--Domino reference: *Configuring trusted OIDC providers* (Domino 14.5 documentation).-->

### 6. Configure Domino REST API

This step configures Domino REST API to use the configured trusted OIDC provider.

<!--**Where:** a JSON file in the Domino REST API `keepconfig.d` directory. This is the REST API side of the trust. It's a file, not a Domino database document.-->

1. Create a JSON file using a text editor.
2. Copy the JSON object to the JSON file and replace the values with your own:

    ```json
    {
    "oidc-idpcat": {
        "domino-oidc-idpcat": {
        "active": true,
        "providerUrl": "https://auth.company.com/auth/protocol/oidc",
        "scope": "$DATA",
        "aud": "some-audience"
        }
    }
    }
    ```

    | Field | Required | Set to | Comes from |
    | :--- | :--- | :--- | :--- |
    | `active` | Optional | `true`<br><br>You can set it to `false` to temporarily disable the configuration without deleting it. | - |
    | `providerUrl` | Yes | Base URL of the Domino OIDC provider, including the OIDC path | step [5](#5-configure-a-trusted-oidc-provider) **Base URL** |
    | `scope` | Yes | A scope expected in the token, such as `$DATA` or `email` | step [4](#4-register-an-oauth-client) **Scope(s)** |
    | `aud` | Yes | A string or array of strings of audiences expected in the token. | step [4](#4-register-an-oauth-client) **Audience(s)** |

3. Save the JSON file in the `keepconfig.d` directory with a name that shows its purpose, for example `oidc-domino145.json`.

    !!! tip

        Use a filename for the JSON file that reveals its purpose. To learn more on how JSON files in `keepconfig.d` are processed, see [Configuration management and overlay hierarchy](../../references/configuration/understandingconfig.md).

### 7. Restart

Restart Domino and Domino REST API.

## Test and troubleshoot

To test your configuration, perform the following:

1. Obtain a token from the Domino OIDC provider using the OAuth client you registered. <!--from step 3).-->
2. Run the following command to call the test endpoint with the token you obtained:

    ```bash
    curl -H "Authorization: Bearer <ACCESS_TOKEN>" https://<REST_API_HOST>/api/v1/userinfo
    ```

    !!! note

        - `/api/v1/userinfo` needs no extra setup and shows login details. 
        - The host and port for `<REST_API_HOST>` depend on your Domino REST API deployment.

If you encounter an error, refer to the following table for troubleshooting guidance.

| Symptom / need | Likely cause | Check / fix |
| :--- | :--- | :--- |
| Token rejected (invalid audience) | `aud` mismatch | Confirm the **Audience(s)** field in step [4](#4-register-an-oauth-client) matches the `aud` value in step [6](#6-configure-domino-rest-api).<!--*Audience(s)* equals step 5 `aud` exactly--><br><br>Make sure to check for trailing slashes or case differences, as `aud` matching is an exact string comparison. |
| Token rejected (missing scope) | `scope` not in token | <!--Token requested with the scope in step 3; step 5 `scope` is one of them--> Request the token using the scope from step [4](#4-register-an-oauth-client), and confirm the step [6](#6-configure-domino-rest-api) `scope` is included in that list. |
| Provider not found / validation fails | Incorrect `providerUrl` | Confirm that `providerUrl` matches the **Base URL** from step [5](#5-configure-a-trusted-oidc-provider) exactly, including `/auth/protocol/oidc` (with no trailing slash mismatch). |
| Token rejected (claims look valid) or TLS errors | Wrong **Trusted root** in step [5](#5-configure-a-trusted-oidc-provider). For example, using `ISRG Root X1` when your certificate was issued by the Domino Micro CA. | **Trusted root** must be the CA that signed the provider's TLS certificate.<br><br>Add a private CA, such as the Domino Micro CA, to **Trusted Roots** in `certstore.nsf` first, and then select it.<br><br>Verify each host name has a valid TLS certificate in `certstore.nsf`. |
| Need token validation details | - | Add `DEBUG_OIDCLogin=1` to `notes.ini` for basic logging.<br><br>**Security note**: remove this setting once troubleshooting is done. Make sure to redact logs before sharing as those include token validation details.<!--**Remove it afterwards**: logs include token validation details. Redact before sharing.--> |

!!! warning "Important"

    Never publish real client secrets, tokens, or audiences. Use placeholders instead, and redact sensitive values from logs and screenshots before sharing.

<!--# Configure Domino REST API to use Domino 14.5 as OIDC provider

## About this task

This guide walks you through configuring HCL Domino 14.5 as an OIDC provider and setting up the Domino REST API to trust it on a single Domino server.

## Before you begin

- Ensure that Domino 14.5 is installed.
- Ensure that Domino REST API v1.1.4 or later is installed.

## Procedure

!!! note

    Make sure Internet site documents are enabled in the server document.

1. Create two Internet site documents in the Domino Directory (`names.nsf`), one for the OIDC provider and another one as a placeholder website to trust it.

    Domino requires at least one Internet site document mapped to the server to be configured for it to trust. The Internet site document for the OIDC provider cannot serve this role, so you need a second one.

    The configured host names in the Internet site documents must point to the same server and also have usable TLS certificates in `certstore.nsf`.

    For details on creating Internet site documents, see [Preparing the OIDC provider's Internet Site document](https://help.hcl-software.com/domino/14.5.0/admin/secu_configure_domino_as_oidc_provider.html?scLang=en#secu_configure_domino_as_oidc_provider__section_hll_1t5_ncc "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} topic in the Domino documentation.

    Expand the sections and use the following images as references when creating the Internet site documents.

    ??? example "Example: Internet site document for OIDC Provider"

        ![Domino OIDC Provider](../../assets/images/domino145oidc1.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc2.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc3.png)

    ??? example "Example: Internet site document for placeholder client site"

        ![Domino OIDC Provider](../../assets/images/domino145oidc4.png)

        ![Domino OIDC Provider](../../assets/images/domino145oidc5.png)

2. Create a Domino OIDC provider.

    Refer to the procedure for [creating a Domino OIDC provider](https://help.hcl-software.com/domino/14.5.0/admin/secu_configure_domino_as_oidc_provider.html?scLang=en#secu_configure_domino_as_oidc_provider__section_mf1_1t5_ncc "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} in the Domino documentation for specific details.

    You can use the following example image as reference when creating the Domino OIDC provider.

    ![Domino OIDC Provider](../../assets/images/domino145oidc6.png){: style="height:60%;width:60%"}

3. Register an OAuth client.

    Refer to the procedure for [registering a new OAuth client](https://help.hcl-software.com/domino/14.5.0/admin/secu_register_oauth_client.html "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} in the Domino documentation for specific details.

    You can use the following example image as reference when registering an OAuth client.

    ![Registered OAuth Client](../../assets/images/domino145oidc7.png){: style="height:60%;width:60%"}

    !!! tip

        - For **Audience(s)**, you can set the value to any value as long as you use the same value later when configuring Domino REST API as shown in the example configuration below. 
        - For **Scope(s)**, `$DATA` is useful for the Domino REST API as it allows you to access everything you have access rights to. You can also narrow it down to give per-app access.
        - For **Redirect URI(s)**, you can set them to your actual login flow destination. 

4. Configure a trusted OIDC provider.

    Refer to the procedure for [configuring trusted OIDC providers](https://help.hcl-software.com/domino/14.5.0/admin/secu_config_http_bearer_auth_t.html?hl=configuring%2Ctrusted%2Coidc%2Cproviders "Opens a new tab"){: target="_blank" rel="noopener noreferrer"}&nbsp;![link image](../../assets/images/external-link.svg){: style="height:15px;width:15px"} in the Domino documentation for specific details.

    You can use the following example image as reference when configuring the trusted OIDC provider.

    ![Trusted OIDC provider](../../assets/images/domino145oidc8.png)

5. Configure Domino REST API to use the configured trusted OIDC provider.

    1. Create a JSON file using a text editor.
    2. Copy the JSON object to the JSON file and set the values. Refer to the table for details.

        ```json
        {
            "oidc-idpcat": {
                "domino-oidc-idpcat": {
                    "active": true,
                    "providerUrl": "https://auth.h.test.us/auth/protocol/oidc",
                    "scope": "$DATA",
                    "aud": "some-audience"
                }
            }
        }
        ```

        | Items | Description |
        | :--- | :--- |
        | `active` | **Optional** - Can be useful for setting to `false` to temporarily disable something without deleting the config entirely. |
        | `providerUrl` | The base URL that includes the name of the OIDC Domino server.<br/><br/>Example: `https://auth.h.test.us/auth/protocol/oidc`<br/>The provided example is based on the details in the example configuration shown in the example images. |
        | `scope` | A scope that is expected to be included in the token from the OIDC provider. For example, `$DATA`,`email`, etc. |
        | `aud` | A string or array of strings of audiences expected to be included in the token. Make sure to use the same value as set in the registered OAuth Client. |

    3. Save the JSON file in the `keepconfig.d` directory.

        !!! tip

            Use a filename for the JSON file that reveals its purpose. To learn more on how JSON files in `keepconfig.d` are processed, see [Configuration management and overlay hierarchy](../../references/configuration/understandingconfig.md).

6. Restart Domino and Domino REST API.

## Additional information

After completing the configuration, you can obtain a token from the Domino OIDC provider and use it to access Domino REST API endpoints. You can use the `/api/v1/userinfo` endpoint as a test endpoint since it does not require additional setup and has the benefit of showing you log in details.

You can add `DEBUG_OIDCLogin=1` to `notes.ini` for basic logging that includes token validation details.

---->