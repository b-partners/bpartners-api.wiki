## 1. Get your __pre__configured VPN client

1.1. Log into `https://<vpn-server-ip>` with `<vpn-server-login>` and `<vpn-server-password>`. To know the proper value, look for /bpartners/vpn in AWS SSM.

1.2. Download you __pre__configured VPN client based on your OS.

1.3. Install it by accepting all terms.

## 2. Connect to BPartners AWS

2.1. As the name suggests, your __pre__configured client should be already configured with the connection information to BPartners AWS. Only one connection should be listed: it's BPartners AWS. Just click on it to connect, and use `<vpn-server-password>` as password.

2.2. Voilà. You are now in the public subnet of BPartners: from there you can access its private subnets (on which are deployed the databases and the computing instances for example).
