---
description: >-
  The Module settings area straightforward and can be accessed through "SaaS
  Settings" menu of the settings page of Concord CRM's Super Admin installation,
  once module is enabled.
---

# ⚙️ 3) Module's General Settings

<figure><img src="../../.gitbook/assets/Screenshot 2025-04-13 at 12.43.21 PM.png" alt=""><figcaption><p>General Settings</p></figcaption></figure>

### General Settings Explained

Here's a breakdown of each setting displayed in General settings tab:

\
**Set Domain**

Define the primary domain under which your SaaS CRM will operate. This domain will be used for subdomain generation. By default, this value will be filled with the CRM installation domain/subdomain. This will be useful if the CRM is installed in the subdomain.

* **Example:** `yourdomain.com` <br>

**Number of Days Before Expiry to Create Invoice** _(Optional - Requires Invoicing Module)_

Specify how many days before a tenant’s subscription expiry an invoice should be generated. Useful for automated billing and giving tenants time to make payments.

* **Example:** Set to `7` to generate the invoice one week before the expiration date.<br>

**Number of Grace Days After Expiry** _(Optional - Requires Invoicing Module)_

Set the number of days a tenant can still access its dashboard after their subscription expires. After this grace period, access will be restricted until payment is placed and Invoice is checked out.

* **Example:** Set to `3` give tenants 3 additional days after the expiration.<br>

#### **Set Landing Page URL** _(Optional - For Custom Landing Pages only)_

Enter the full URL of a potential custom landing page, especially useful when hosting a separate CMS (e.g., WordPress) for marketing content.

* **Example:** `https://yourdomain.com/marketing-homepage`

\
\
**Landing Page Mode** _(Optional - For Custom Landing Pages only)_

Choose how the landing page should be presented:

* **Proxy:** Loads the landing page content directly at the root domain (e.g., `https://yourdomain.com`) without redirecting.
* **Redirect:** Visitors to the landing page URL will be redirected to the provided landing page URL.\
  <br>

**Select Landing Page**

If you’re using the built-in landing page builder, select which of the available pages should be displayed when the landing page mode is set to use internal pages.<br>

#### **Use the Landing Page URL**

This toggle determines whether the system should use the **custom landing page URL** or the **internally selected landing page template**.

* **Yes:** Uses the URL specified in “Set Landing Page URL”.
* **No:** Uses the landing page selected from the internal builder.<br>

#### **Enable Domain Registration**

Allow tenants to map and register their **custom domains** to their CRM instance. Useful for white-labeled experiences.<br>

#### **Enable Subdomain Registration**

Allow tenants to use **subdomains** (e.g., `tenant.yourdomain.com`) to access their CRM. Subdomains will be automatically generated based on the tenant identifier or the provided subdomain identifier.<br>

#### **Enable Tenant Registration**

Enable or disable **public registration** of new tenants. When enabled, new tenants can sign up and be auto provisioned directly from the frontend's landing page.

