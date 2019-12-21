We host our site on [Netlify](https://www.netlify.com). Netlify is a hosting service that is geared towards static sites and offers a lot of advantages over Github pages such as deploy previews of pull requests, faster page loads, and great support for all static site generators.

Configuration of our site is mostly contained in the _netlify.toml_ file at the root of the repo. [See the Netlify documentation for more details](https://docs.netlify.com/configure-builds/file-based-configuration/#sample-file).

Other settings for our site (such as our Netlify domain name and SSL settings) can be changed by logging into www.netlify.com.

DNS records for our site (CNAME, A records, etc.) can be changed by logging into our domain name registrar (ex. godaddy, dreamhost, etc) and changing DNS records for our domain.