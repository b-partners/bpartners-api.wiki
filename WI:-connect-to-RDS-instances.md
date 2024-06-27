## 1. Connect to BPartners AWS

Our RDS instances are not publicly accessible: [connect to BPartners AWS via VPN](https://github.com/b-partners/bpartners-api/wiki/WI:-establish-VPN-to-BPartners-AWS) first.

## 2. Connect to RDS

3.1. Retrieve database access credentials from AWS SSM Parameters
The needed credentials to access BPartners database are stored in SSM Parameters under `/bpartners/${Env}/db/user/username` for the username, under `/bpartners/${Env}/db/user/password` for the password and under `/bpartners/${Env}/db/identifier` for the database url.

3.2. Use your favorite tool to connect to that database (you can directly use the public url as you already have access to the private subnet through the VPN)