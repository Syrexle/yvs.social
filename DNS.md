# Pointing yvs.social at GitHub Pages (Namecheap)

The site is served by GitHub Pages from this repo, with the custom domain `yvs.social` (see `CNAME`).

## 1. Namecheap records

Namecheap → **Domain List** → `yvs.social` → **Manage** → **Advanced DNS** → *Host Records*.

First **delete** the defaults Namecheap adds to a new domain:

- the `CNAME` record for `www` → `parkingpage.namecheap.com.`
- any **URL Redirect Record** for `@` (or `www`)

Then add:

| Type         | Host  | Value                | TTL       |
|--------------|-------|----------------------|-----------|
| A Record     | `@`   | `185.199.108.153`    | Automatic |
| A Record     | `@`   | `185.199.109.153`    | Automatic |
| A Record     | `@`   | `185.199.110.153`    | Automatic |
| A Record     | `@`   | `185.199.111.153`    | Automatic |
| CNAME Record | `www` | `syrexle.github.io.` | Automatic |

Optional IPv6 (AAAA records, host `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.

## 2. Check propagation

```bash
dig +short yvs.social
dig +short www.yvs.social
```

You should see the four `185.199.10x.153` addresses and `syrexle.github.io.`. This usually takes minutes, occasionally a few hours.

## 3. Enforce HTTPS

Once DNS resolves, GitHub issues a certificate (can take up to ~an hour). Then tick **Enforce HTTPS** in repo **Settings → Pages**, or:

```bash
gh api -X PUT repos/Syrexle/yvs.social/pages -F https_enforced=true
```

(The call fails with "certificate does not exist yet" until the certificate is issued; just retry later.)
