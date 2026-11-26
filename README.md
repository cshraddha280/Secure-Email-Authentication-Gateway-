Secure Email Authentication Gateway

Project Overview

The Secure Email Authentication Gateway is an educational project that demonstrates email authentication using SPF, DKIM, and DMARC protocols.

It analyzes email authentication results and checks DNS records to understand email security.

Objectives

- Understand SPF, DKIM, and DMARC.
- Check SPF and DMARC DNS records.
- Generate an RSA public-private key pair.
- Generate a DKIM signature for a sample email.
- Demonstrate DMARC monitoring policy.
- Generate an email security summary report.

Technologies Used

- Python
- Google Colab
- dnspython
- dkimpy
- Cryptography
- Requests

Modules

1. Email Header Analysis
2. SPF DNS Record Checker
3. DKIM Key Generation
4. DKIM Email Signing
5. DKIM Key Pair Verification
6. DMARC Policy Configuration
7. Final Security Report

Project Output

The project displays SPF, DKIM, and DMARC authentication information and generates a final security report.

Important Note

This is an educational demonstration. DKIM key-pair verification is performed locally. Full DKIM DNS-based email verification and real-domain DNS configuration are not implemented.

Conclusion

This project demonstrates the basic working principles of email authentication protocols and helps understand how SPF, DKIM, and DMARC improve email security.

Author

Shraddha Chauhan
