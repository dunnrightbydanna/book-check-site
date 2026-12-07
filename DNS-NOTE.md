# Porkbun DNS — the one step left (Danna does this signed in at Porkbun)

The site itself is live on GitHub Pages. To make **dunnrightbydanna.com**
point at it, sign in at Porkbun, open the domain's DNS records, and:

1. **Delete** the existing **A** records on `@` (the Porkbun parking ones).
2. **Add four A records**, host `@`, one for each address:
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. **Add one CNAME record**: host `www` → `dunnrightbydanna.github.io`
4. Leave everything else (WHOIS privacy, auto-renew, domain lock) as is.

That's all. DNS can take a little while to spread. After it does, GitHub
issues the site's HTTPS certificate on its own; then `dunnrightbydanna.com/check`
and `dunnrightbydanna.com/fair` will open the real check pages.
