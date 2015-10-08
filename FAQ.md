## How can I get HTTPS/TLS support for my subdomain?
Add a '//CF' in the line of your requested subdomain, see [here](https://github.com/js-org/dns.js.org/blob/master/cnames_active.js#L17-L21).

## Why did my subdomain.github.io disappear?
This is what happens when you add a CNAME file to a user/organisation GitHub page. It redirects to subdomain.js.org which doesn't exist yet. This is only temporary behaviour till the js.org subdomain is activated.