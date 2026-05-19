# claraschaep.com

Author website for Clara Schaep — [www.claraschaep.com](https://www.claraschaep.com)

## Files

```
index.html   → main website
style.css    → all styling
CNAME        → links GitHub Pages to your domain
images/
  Cover_Last_Table_KDP.jpg  → book cover
```

## How to deploy

### 1. Create GitHub repository
- Go to github.com and click **New repository**
- Name it exactly: `claraschaep.github.io`
- Set it to **Public**
- Click **Create repository**

### 2. Upload files
- Click **uploading an existing file**
- Drag all files + the `images` folder
- Click **Commit changes**

### 3. Enable GitHub Pages
- Go to **Settings → Pages**
- Source: **Deploy from a branch**
- Branch: **main** → **/ (root)**
- Click **Save**

### 4. Link your domain in Combell
Log into Combell and add these DNS records:

| Type  | Name | Value              |
|-------|------|--------------------|
| A     | @    | 185.199.108.153    |
| A     | @    | 185.199.109.153    |
| A     | @    | 185.199.110.153    |
| A     | @    | 185.199.111.153    |
| CNAME | www  | claraschaep.github.io |

### 5. Add domain in GitHub
- Go to **Settings → Pages → Custom domain**
- Enter: `www.claraschaep.com`
- Check **Enforce HTTPS**

DNS propagation takes 10–30 minutes.
