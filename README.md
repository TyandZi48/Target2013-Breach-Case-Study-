# Target 2013 Data Breach - Case Study

## Overview
In 2013, Target Corporation suffered one of the largest retail data breaches in history. Attackers stole the credit and debit card information of approximately 40 million customers and personal data of up to 70 million more. This case study analyzes how the attack happened, what security failures allowed it, and what could have prevented it.
## How the Attackers Got In

The breach began with a third-party HVAC vendor called Fazio Mechanical Services. Here is the attack timeline:

1. Attackers sent a phishing email to Fazio Mechanical employees and stole their login credentials
2. Fazio had remote access to Target's network for monitoring heating and cooling systems
3. Attackers used those stolen credentials to log into Target's vendor portal
4. Once inside Target's network they moved laterally until they reached the point of sale (POS) systems
5. They installed malware called BlackPOS onto Target's checkout registers
6. The malware scraped credit and debit card data from memory every time a customer swiped their card
7. Stolen data was collected and sent to external servers controlled by the attackers
8.
9.  ## What Data Was Stolen
- 40 million credit and debit card numbers stolen from POS systems
- 70 million customer records stolen including names, addresses, phone numbers and emails
- Card data included full magnetic stripe information allowing attackers to create counterfeit cards
- The breach occurred between November 27 and December 15, 2013 — peak holiday shopping season

- ## What Could Have Prevented It

1. Least Privilege Access - Vendors should only have access to the specific systems they need. Fazio needed HVAC access only, not the entire network
2. Network Segmentation - Payment systems should be completely isolated from vendor access and other internal networks
3. Multi-Factor Authentication - Stolen credentials alone should not be enough to access a network
4. Vendor Security Requirements - Target should have required all third party vendors to meet minimum cybersecurity standards before granting access
5. Alert Response Protocol - The FireEye alerts should have triggered an immediate incident response. Ignored alerts cost Target everything
6. Regular Security Audits - POS systems should be regularly scanned for malware especially before high traffic periods like the holidays

7. ## What I Learned From This Case Study

This breach taught me several critical lessons that apply directly to SOC analyst work:

- Third party risk is real - An attacker does not need to break down the front door if a vendor left the back door open
- Least privilege is not optional - Every user and vendor should have the minimum access needed to do their job and nothing more
- Alerts mean nothing if nobody responds - Having security tools is only half the job. A SOC analyst must act on alerts immediately
- Network segmentation saves companies - If payment systems had been isolated the attackers could not have moved from the HVAC vendor portal to the registers
- Human error is the biggest vulnerability - From the phishing email that started it all to the ignored FireEye alerts, people were the weakest link at every stage

This case study connects directly to my honeypot project where I deployed a deception-based security tool to detect unauthorized access attempts — the same concept Target needed more of in 2013.
