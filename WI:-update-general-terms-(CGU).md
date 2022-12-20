1. Upload pdf to s3 bucket titled `legal.bpartners.app`. Corresponding file can be accessed at `https://legal.bpartners.app/<new_filename>.pdf`. Make sure file is public.
2. Add flyway migration script in BPartners Backend: old file should be disabled in favor of new file in database
3. On web-landing, update REACT_APP_CGU_URL to `https://legal.bpartners.app/<new_filename>.pdf`