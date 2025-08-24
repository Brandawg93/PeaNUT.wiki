This guide covers how to set up PeaNUT behind various reverse proxies, including configuration for base paths and static asset handling.

## Table of Contents

- [Overview](#overview)
- [Base Path Configuration](#base-path-configuration)
- [Nginx Configuration](#nginx-configuration)
- [Apache Configuration](#apache-configuration)
- [Caddy Configuration](#caddy-configuration)
- [Traefik Configuration](#traefik-configuration)
- [Docker Compose Examples](#docker-compose-examples)
- [Troubleshooting](#troubleshooting)

## Overview

PeaNUT supports running behind a reverse proxy with dynamic base path configuration. This allows you to:

- Serve PeaNUT under a sub-path (e.g., `/peanut` or `/my-app`)
- Run multiple applications on the same domain
- Use SSL termination at the reverse proxy level
- Handle static assets correctly with base paths

**Key Feature**: PeaNUT's dynamic base path support allows you to change the base path at runtime using the `BASE_PATH` environment variable, without requiring a rebuild of the application.

> **Version Requirement**: This feature is only available in PeaNUT versions 5.13.0 and above. If you're using an older version, please upgrade to access dynamic base path support.

## Base Path Configuration

PeaNUT uses the `BASE_PATH` environment variable to configure the base path. This variable is used by the application's middleware to handle routing correctly.

### Environment Variables

| Variable            | Default   | Description                                       |
| ------------------- | --------- | ------------------------------------------------- |
| BASE_PATH           | undefined | Base path for reverse proxy (e.g., `/peanut`)     |

### Environment Variable Usage

```bash
BASE_PATH=/peanut
```

### Docker Compose Example

```yaml
services:
  peanut:
    image: brandawg93/peanut:latest
    container_name: PeaNUT
    ports:
      - 8080:8080
    environment:
      - WEB_PORT=8080
      - BASE_PATH=/peanut
    restart: unless-stopped
```

### How Base Path Works

With `BASE_PATH=/peanut` configured:

- The application will be accessible at `http://localhost:8080/peanut`
- API endpoints will be available at `http://localhost:8080/peanut/api/*`
- The root path `http://localhost:8080` will still work for backward compatibility
- All internal navigation will automatically include the base path

## Nginx Configuration

### Method 1: HTML Substitution (Recommended)

This method modifies the HTML response to rewrite static asset paths.

#### Basic Configuration

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location /peanut {
        proxy_pass http://127.0.0.1:8080/peanut;  # Use IPv4 address to avoid IPv6 issues
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Comprehensive static assets path fixing for base path
        set $url_prefix peanut;
        sub_filter          '/_next/'          '/$url_prefix/_next/';
        sub_filter          '/icon.svg'        '/$url_prefix/icon.svg';
        sub_filter          '/favicon.ico'     '/$url_prefix/favicon.ico';
        sub_filter_once     off;
        sub_filter_types    *;
    }
}
```

#### SSL Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/your/certificate.crt;
    ssl_certificate_key /path/to/your/private.key;

    location /peanut {
        proxy_pass http://127.0.0.1:8080/peanut;  # Use IPv4 address to avoid IPv6 issues
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Comprehensive static assets path fixing for base path
        set $url_prefix peanut;
        sub_filter          '/_next/'          '/$url_prefix/_next/';
        sub_filter          '/icon.svg'        '/$url_prefix/icon.svg';
        sub_filter          '/favicon.ico'     '/$url_prefix/favicon.ico';
        sub_filter_once     off;
        sub_filter_types    *;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

### Method 2: URL Rewriting (Alternative)

This method rewrites URLs at the proxy level without modifying HTML content.

#### Basic Configuration

```nginx
server {
    listen 80;
    server_name your-domain.com;

    # Reverse proxy configuration
    location /peanut {
        proxy_pass          http://127.0.0.1:8080/peanut;  # Use IPv4 address to avoid IPv6 issues
        proxy_http_version  1.1;
        proxy_set_header    Host               $host;
        proxy_set_header    X-Real-IP          $remote_addr;
        proxy_set_header    X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Proto  $scheme;
    }

    # Rewrite static assets when and only when the referer comes from PeaNUT
    if ($http_referer ~ ^https?://[^/]+/peanut/?$) {
        set $peanut_base_url /peanut;   # NOTE: variable in Nginx is globally visible
        
        rewrite  ^/_next/static/(.+)    $peanut_base_url/_next/static/$1;
        rewrite  ^/favicon.ico([?].+)*  $peanut_base_url/favicon.ico$1;
        rewrite  ^/icon.svg([?].+)*     $peanut_base_url/icon.svg$1;
    }
}
```

#### SSL Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/your/certificate.crt;
    ssl_certificate_key /path/to/your/private.key;

    # Reverse proxy configuration
    location /peanut {
        proxy_pass          http://127.0.0.1:8080/peanut;  # Use IPv4 address to avoid IPv6 issues
        proxy_http_version  1.1;
        proxy_set_header    Host               $host;
        proxy_set_header    X-Real-IP          $remote_addr;
        proxy_set_header    X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header    X-Forwarded-Proto  $scheme;
    }

    # Rewrite static assets when and only when the referer comes from PeaNUT
    if ($http_referer ~ ^https?://[^/]+/peanut/?$) {
        set $peanut_base_url /peanut;
        
        rewrite  ^/_next/static/(.+)    $peanut_base_url/_next/static/$1;
        rewrite  ^/favicon.ico([?].+)*  $peanut_base_url/favicon.ico$1;
        rewrite  ^/icon.svg([?].+)*     $peanut_base_url/icon.svg$1;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

### Method Comparison

| Aspect | Method 1: HTML Substitution | Method 2: URL Rewriting |
|--------|---------------------------|------------------------|
| **Reliability** | ✅ Always works | ⚠️ Depends on referer headers |
| **Performance** | ❌ HTML parsing overhead | ✅ Direct URL rewriting |
| **Compression** | ❌ May require disabling gzip | ✅ Supports compression |
| **Preload Issues** | ❌ Can cause font preload problems | ✅ No preload issues |
| **404 Errors** | ❌ Can cause server log noise | ✅ Clean logs |
| **Complexity** | ✅ Simple to understand | ⚠️ More complex logic |
| **Browser Compatibility** | ✅ Works with all browsers | ⚠️ May not work with some clients |

**Recommendation**: Use Method 1 (HTML Substitution) for most cases. Use Method 2 (URL Rewriting) if you need better performance, support compression, or want cleaner server logs.

### Multiple Applications

```nginx
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    ssl_certificate /path/to/your/certificate.crt;
    ssl_certificate_key /path/to/your/private.key;

    # PeaNUT application
    location /peanut {
        proxy_pass http://127.0.0.1:8080/peanut;  # Use IPv4 address to avoid IPv6 issues
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        set $url_prefix peanut;
        sub_filter          '/_next/'          '/$url_prefix/_next/';
        sub_filter          '/icon.svg'        '/$url_prefix/icon.svg';
        sub_filter          '/favicon.ico'     '/$url_prefix/favicon.ico';
        sub_filter_once     off;
        sub_filter_types    *;
    }

    # Another application
    location /other-app {
        proxy_pass http://127.0.0.1:8081;  # Use IPv4 address to avoid IPv6 issues
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Apache Configuration

### Method 1: HTML Substitution (Recommended)

#### Basic Configuration

```apache
<VirtualHost *:80>
    ServerName your-domain.com

    ProxyPreserveHost On
    ProxyPass /peanut http://127.0.0.1:8080/peanut
    ProxyPassReverse /peanut http://127.0.0.1:8080/peanut

    # Fix static assets paths
    <Location /peanut>
        ProxyPass http://127.0.0.1:8080/peanut
        ProxyPassReverse http://127.0.0.1:8080/peanut
        
        # Use mod_substitute to fix static asset paths
        AddOutputFilterByType SUBSTITUTE text/html
        Substitute "s|/_next/|/peanut/_next/|i"
        Substitute "s|/icon.svg|/peanut/icon.svg|i"
        Substitute "s|/favicon.ico|/peanut/favicon.ico|i"
    </Location>
</VirtualHost>
```

#### SSL Configuration

```apache
<VirtualHost *:443>
    ServerName your-domain.com
    
    SSLEngine on
    SSLCertificateFile /path/to/your/certificate.crt
    SSLCertificateKeyFile /path/to/your/private.key

    ProxyPreserveHost On
    ProxyPass /peanut http://127.0.0.1:8080/peanut
    ProxyPassReverse /peanut http://127.0.0.1:8080/peanut

    <Location /peanut>
        ProxyPass http://127.0.0.1:8080/peanut
        ProxyPassReverse http://127.0.0.1:8080/peanut
        
        AddOutputFilterByType SUBSTITUTE text/html
        Substitute "s|/_next/|/peanut/_next/|i"
        Substitute "s|/icon.svg|/peanut/icon.svg|i"
        Substitute "s|/favicon.ico|/peanut/favicon.ico|i"
    </Location>
</VirtualHost>
```

### Method 2: URL Rewriting (Alternative)

Apache can also use `mod_rewrite` for URL rewriting, similar to the nginx approach:

```apache
<VirtualHost *:80>
    ServerName your-domain.com

    ProxyPreserveHost On
    ProxyPass /peanut http://127.0.0.1:8080/peanut
    ProxyPassReverse /peanut http://127.0.0.1:8080/peanut

    # Rewrite static assets based on referer
    RewriteEngine On
    RewriteCond %{HTTP_REFERER} ^https?://[^/]+/peanut/?$
    RewriteRule ^/_next/static/(.+)$ /peanut/_next/static/$1 [L]
    RewriteCond %{HTTP_REFERER} ^https?://[^/]+/peanut/?$
    RewriteRule ^/favicon\.ico(.*)$ /peanut/favicon.ico$1 [L]
    RewriteCond %{HTTP_REFERER} ^https?://[^/]+/peanut/?$
    RewriteRule ^/icon\.svg(.*)$ /peanut/icon.svg$1 [L]
</VirtualHost>
```

## Caddy Configuration

### Basic Configuration

```caddyfile
your-domain.com {
    reverse_proxy /peanut/* 127.0.0.1:8080 {
        header_up Host {host}
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
    
    # Handle static assets with base path
    @peanut {
        path /peanut/*
    }
    
    handle @peanut {
        reverse_proxy 127.0.0.1:8080 {
            header_up Host {host}
            header_up X-Real-IP {remote_host}
            header_up X-Forwarded-For {remote_host}
            header_up X-Forwarded-Proto {scheme}
        }
        
        # Note: Caddy doesn't have built-in HTML substitution
        # You may need to use a custom plugin or handle this differently
    }
}
```

## Traefik Configuration

### Docker Compose with Traefik

```yaml
version: '3.8'

services:
  traefik:
    image: traefik:v2.10
    container_name: traefik
    command:
      - "--api.insecure=true"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
    ports:
      - "80:80"
      - "443:443"
      - "8080:8080"  # Traefik dashboard
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./traefik.yml:/etc/traefik/traefik.yml:ro
    restart: unless-stopped

  peanut:
    image: brandawg93/peanut:latest
    container_name: PeaNUT
    environment:
      - WEB_PORT=8080
      - BASE_PATH=/peanut
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.peanut.rule=Host(`your-domain.com`) && PathPrefix(`/peanut`)"
      - "traefik.http.routers.peanut.entrypoints=websecure"
      - "traefik.http.routers.peanut.tls.certresolver=letsencrypt"
      - "traefik.http.services.peanut.loadbalancer.server.port=8080"
    restart: unless-stopped
```

## Docker Compose Examples

### Complete Setup with Nginx

```yaml
version: '3.8'

services:
  peanut:
    image: brandawg93/peanut:latest
    container_name: PeaNUT
    environment:
      - WEB_PORT=8080
      - BASE_PATH=/peanut
    restart: unless-stopped
    networks:
      - peanut-network

  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - peanut
    restart: unless-stopped
    networks:
      - peanut-network

networks:
  peanut-network:
    driver: bridge
```

**nginx.conf:**
```nginx
events {
    worker_connections 1024;
}

http {
    upstream peanut {
        server peanut:8080;
    }

    server {
        listen 80;
        server_name your-domain.com;

        location /peanut {
            proxy_pass http://peanut/peanut;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            
            set $url_prefix peanut;
            sub_filter          '/_next/'          '/$url_prefix/_next/';
            sub_filter          '/icon.svg'        '/$url_prefix/icon.svg';
            sub_filter          '/favicon.ico'     '/$url_prefix/favicon.ico';
            sub_filter_once     off;
            sub_filter_types    *;
        }
    }
}
```

## Troubleshooting

### Common Issues

#### 1. Connection Refused Errors

**Symptoms:** Nginx logs show "connection refused: ... [::]1:8080 ..." errors.

**Solution:** Use `127.0.0.1` instead of `localhost` in your `proxy_pass` directive to avoid IPv6 resolution issues.

**Correct:**
```nginx
proxy_pass http://127.0.0.1:8080/peanut;
```

**Incorrect:**
```nginx
proxy_pass http://localhost:8080/peanut;  # May resolve to IPv6 [::]1
```

#### 2. Static Assets Not Loading (404 Errors)

**Symptoms:** Images, CSS, JS files, favicon, or fonts return 404 errors when accessed under base path.

**Solution:** Ensure your reverse proxy configuration includes comprehensive `sub_filter` directives (nginx) or equivalent substitutions (Apache) to rewrite static asset paths.

**Example (Nginx Method 1):**
```nginx
set $url_prefix peanut;
sub_filter          '/_next/'          '/$url_prefix/_next/';
sub_filter          '/icon.svg'        '/$url_prefix/icon.svg';
sub_filter          '/favicon.ico'     '/$url_prefix/favicon.ico';
sub_filter_once     off;
sub_filter_types    *;
```

**Example (Nginx Method 2):**
```nginx
if ($http_referer ~ ^https?://[^/]+/peanut/?$) {
    set $peanut_base_url /peanut;
    rewrite  ^/_next/static/(.+)    $peanut_base_url/_next/static/$1;
    rewrite  ^/favicon.ico([?].+)*  $peanut_base_url/favicon.ico$1;
    rewrite  ^/icon.svg([?].+)*     $peanut_base_url/icon.svg$1;
}
```

**Example (Apache):**
```apache
AddOutputFilterByType SUBSTITUTE text/html
Substitute "s|/_next/|/peanut/_next/|i"
Substitute "s|/icon.svg|/peanut/icon.svg|i"
Substitute "s|/favicon.ico|/peanut/favicon.ico|i"
```

#### 3. Font Preload Issues

**Symptoms:** Browser console shows warnings about unused preload resources, or font files fail to load with 404 errors.

**Solution:** 
- **Method 1**: The `/_next/` sub_filter rule should handle most font preload issues
- **Method 2**: URL rewriting avoids preload issues entirely

**Debug:** Check browser developer tools Network tab for any font files (`.woff2`, `.woff`, `.ttf`) that are being requested without the base path prefix.

#### 4. Infinite Redirects

**Symptoms:** Browser shows "too many redirects" error.

**Solution:** Check that your reverse proxy is not creating redirect loops. Ensure the `proxy_pass` URL matches the location path.

**Correct:**
```nginx
location /peanut {
    proxy_pass http://127.0.0.1:8080/peanut;
}
```

**Incorrect:**
```nginx
location /peanut {
    proxy_pass http://127.0.0.1:8080;  # Missing /peanut
}
```

#### 5. API Endpoints Not Working

**Symptoms:** API calls return 404 or incorrect responses.

**Solution:** Verify that the `BASE_PATH` environment variable is set correctly and that your reverse proxy is forwarding all headers properly.

#### 6. Authentication Issues

**Symptoms:** Login fails or authentication doesn't work properly.

**Solution:** Ensure your reverse proxy is forwarding the correct headers, especially `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto`.

### Debugging Steps

1. **Check PeaNUT logs:**
   ```bash
   docker logs PeaNUT
   ```

2. **Test direct access:**
   ```bash
   curl http://127.0.0.1:8080/peanut/api/ping
   ```

3. **Check reverse proxy logs:**
   ```bash
   # Nginx
   tail -f /var/log/nginx/error.log
   
   # Apache
   tail -f /var/log/apache2/error.log
   ```

4. **Verify environment variables:**
   ```bash
   docker exec PeaNUT env | grep BASE_PATH
   ```

5. **Test static assets directly:**
   ```bash
   curl -I http://your-domain.com/peanut/favicon.ico
   curl -I http://your-domain.com/peanut/_next/static/css/app.css
   ```

### Testing Your Configuration

1. **Test the base path:**
   ```bash
   curl -I http://your-domain.com/peanut
   ```

2. **Test API endpoints:**
   ```bash
   curl http://your-domain.com/peanut/api/ping
   ```

3. **Test static assets:**
   ```bash
   curl -I http://your-domain.com/peanut/_next/static/css/app.css
   curl -I http://your-domain.com/peanut/favicon.ico
   curl -I http://your-domain.com/peanut/icon.svg
   ```

4. **Test in browser:**
   - Navigate to `http://your-domain.com/peanut`
   - Check browser developer tools for any 404 errors
   - Verify that all images, styles, and fonts load correctly
   - Check the Network tab for any failed requests

## Additional Resources

- [Next.js Documentation - Base Path](https://nextjs.org/docs/app/api-reference/next-config-js/basePath)
- [Nginx Documentation - Module ngx_http_sub_module](http://nginx.org/en/docs/http/ngx_http_sub_module.html)
- [Apache Documentation - mod_substitute](https://httpd.apache.org/docs/2.4/mod/mod_substitute.html)

## Support

If you encounter issues with reverse proxy setup, please:

1. Check the troubleshooting section above
2. Review your configuration against the examples provided
3. Check the application logs for error messages
4. Open an issue on GitHub with your configuration and error details
