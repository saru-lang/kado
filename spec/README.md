# What kado is

This is a draft until the first feature is built.

kado is a web server that serves files, passes requests on to other servers, and gets and renews certificates by itself. It is for people who run websites with [Caddy](https://caddyserver.com).

## What it does

The usual directives of a Caddyfile, files with compression and caching, a proxy that spreads requests over several servers, HTTPS with certificates from an authority such as Let's Encrypt, and HTTP/2.

## What it does not do

The modules of Caddy, its JSON configuration, HTTP/3, and TLS before 1.3, so very old clients cannot connect.

## What is to be proved

No request reads a file outside of the directory of the site, and kado and the server behind it always agree where a request ends.
