## 1 - Connect to Bpartners to RDS Instances

To connect to Bpartners RDS Instances, please follow these WI: 
* [connect to BPartners AWS via VPN](https://github.com/b-partners/bpartners-api/wiki/WI:-establish-VPN-to-BPartners-AWS)
* [connect to Bpartners RDS Instances](https://github.com/b-partners/bpartners-api/wiki/WI%3A-connect-to-RDS-instances)

## 2 - Run the functions to get invoicing informations
Once you are connected to the desired RDS Instance, run one of the following SQL statements to get invoicing informations:

* **To get invoicing info between two dates**

      select * from get_invoicing_info(<date_from>, <date_to>);

    The dates must be in the format: 'YYYY-MM-DD HH:MM:SS' 

**NB: Use the 24h format, and 00:00:00 is not allowed, instead use 12:00:00**

example: ``` select * from get_invoicing_info('2022-01-01 01:00:00', '2023-02-23 11:59:59 PM');```

* **To get invoicing informations by year and month**

      select * from get_invoicing_info_by_year_and_month(<year>, <month_number>);

example: ``` select * from get_invoicing_info_by_year_and_month(2023, 3); ```

This will output the invoicing info for April 2023.

* **To get invoicing information during an year**

      select * from get_annual_invoicing_info(<year>);

example: ``` select * from get_annual_invoicing_info(2023);```

This will output all the invoicing informations from january 2023 to december 2023.
