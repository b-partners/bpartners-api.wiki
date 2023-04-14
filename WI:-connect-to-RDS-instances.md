## 1. Connect to BPartners AWS

Our RDS instances are not publicly accessible: [connect to BPartners AWS via VPN](https://github.com/b-partners/bpartners-api/wiki/WI:-establish-VPN-to-BPartners-AWS) first.

## 2. Connect to BPartners Bastion

BPartners Bastion is the EC2 instance that is deployed in the public subnet, from where you can access the private subnet.
In a totally clean architecture, it should be a super strong instance, exceptionally hardened as it is publicly exposed.

However for simplicity, we decided to use our OpenVPN server as Bastion.

2.1. `ssh -i "vpn-keypair.pem" openvpnas@ec2-15-236-35-248.eu-west-3.compute.amazonaws.com`

vpn-keypair.pem can be found in AWS SSM by looking for /bpartners/vpn

2.2. You can now access BPartners private network from there, where RDS instances are deployed

## 3. Connect to RDS

3.1. Determine RDS instance private IP

A simple dig /!\ from the Bastion (otherwise you will get public IPs) /!\ is enough:
```
$ dig preprod-storage-bpartners-database-tqxglg3fziv2.cqcxfm28ni4g.eu-west-3.rds.amazonaws.com
> ec2-13-39-78-253.eu-west-3.compute.amazonaws.com. 20 IN	A 172.31.19.175
```

3.2. Use your favorite tool to connect to that private IP address (do /!\ not /!\ use the Amazon URL, as it will be translated to a public IP and you won't get into the private subnet)