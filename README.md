# Hearts Trading static site

A plain HTML and CSS site providing the public home, support, privacy and terms URLs needed for the private Astra Agent Bridge integration. It is designed to publish directly from the root of the `main` branch with GitHub Pages.

No analytics, tracking, cookies, forms, third-party scripts, external fonts, build tools or server-side services are used.

## Before publication

- Obtain operator/legal review of the privacy policy, terms and the use of **Hearts Trading** as the public project/brand name. No formal legal entity, registration number, jurisdiction, address or phone number has been supplied or asserted.
- Confirm that `astra.williams@heartstrading.com` is monitored and approved for public support and security enquiries.
- A legitimate demo recording URL is still required for the later ChatGPT Business submission after the Business → MCP → Agent Bridge end-to-end acceptance passes. Do not publish a placeholder or fabricated video URL.

## Create and publish the GitHub repository

1. On GitHub, create an empty repository for this site. Do not initialize it with another README, license or `.gitignore`.
2. Add that repository as this local repository's `origin`, ensure the branch is named `main`, and push `main`.
3. In the repository, open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, then choose `main` and `/ (root)` and save.
4. GitHub recommends verifying the domain before assigning it to the site. In the owning personal or organization account, open **Settings → Pages**, add `heartstrading.com`, publish the exact TXT record GitHub supplies, wait for DNS propagation, verify it, and retain that TXT record.
5. In the site's **Settings → Pages**, set the custom domain to `heartstrading.com`. The tracked root `CNAME` already contains that exact domain.
6. Wait for GitHub Pages to validate the DNS and issue the certificate. When available, enable **Enforce HTTPS**.

Official references:

- [Managing a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site)
- [Verifying a custom domain for GitHub Pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages)
- [Securing GitHub Pages with HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https)
- [Configuring a Pages publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Namecheap Advanced DNS plan

Perform these changes only after the GitHub custom domain has been added to the Pages settings. GitHub currently documents these apex `A` records:

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

GitHub also documents optional IPv6 support. If enabled, keep the `A` records and add:

| Type | Host | Value |
| --- | --- | --- |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

For `www`, add one `CNAME` record whose host is `www` and whose value is the repository owner's GitHub Pages default domain, such as `OWNER.github.io` (replace `OWNER` with the real GitHub account or organization). Do not include the repository name. With `heartstrading.com` configured as the custom domain and both records present, GitHub Pages redirects `www.heartstrading.com` to `heartstrading.com`.

Do not use wildcard DNS records. Remove or change only conflicting web-hosting records after identifying them precisely.

### Mail DNS must be preserved

**Do not change or remove any existing MX record, Namecheap Private Email record, SPF record, DKIM record, DMARC record, mail-related CNAME, or unrelated TXT record.** Change only the web-hosting `A`, `AAAA` or `www` `CNAME` records specifically required for GitHub Pages. DNS changes can take up to 24 hours to propagate.

## Local review

Serve the repository root with any local static HTTP server and open `/`, `/support/`, `/privacy/` and `/terms/`. The site has no build step.
