## 1 - Connect to Bpartners to RDS Instances

To connect to Bpartners RDS Instances, please follow these WI: 
* [connect to BPartners AWS via VPN](https://github.com/b-partners/bpartners-api/wiki/WI:-establish-VPN-to-BPartners-AWS)
* [connect to Bpartners RDS Instances](https://github.com/b-partners/bpartners-api/wiki/WI%3A-connect-to-RDS-instances)

## 2 - Run the functions to get billing informations
Once you are connected to the desired RDS Instance, run one of the following SQL statements to get billing informations:

* **To get billing info between two dates**

      select * from get_billing_info(<date_from>, <date_to>);

    The dates must be in the format: 'YYYY-MM-DD HH:MM:SS' 

**NB: Use the 24h format, and 00:00:00 is not allowed, instead use 12:00:00**

example: ``` select * from get_billing_info('2022-01-01 01:00:00', '2023-02-23 11:59:59 PM');```

* **To get billing informations by year and month**

      select * from get_billing_info_by_year_and_month(<year>, <month_number>);

example: ``` select * from get_billing_info_by_year_and_month(2023, 3); ```

This will output the billing info for April 2023.

* **To get billing information during an year**

      select * from get_annual_billing_info(<year>);

example: ``` select * from get_annual_billing_info(2023);```

This will output all the billing informations from january 2023 to december 2023.
