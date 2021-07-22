This wiki contains instructions to perform the manual Certification Authority configuration.

# Configure CRL and OCSP

Configuring CRL and OCSP is required so that SSL clients can check whether SSL certificates are revoked or still valid. It is important to do this before issuing any certificate, because certificates contain this information as part of their public key.

1. Manage the CA

    - Login to the jump server, open the Certification Authority console and connect to the CA:
        ![RetargetCA](media/caConsole1.png)
        ![ConnectedCA](media/caConsole2.png)

2. Configure CRL and OCSP extensions

    - Right click/properties on the CA and go to the Extensions tab. Configure the CDP and AIA URLs.

    - The CA public FQDN is `ca` followed by the public domain defined in the JSON parameter `publicDomainName` prior to deployment. We are using `ca.stackadfslab.com` in the example.

    - Use the URLs below with your own CA FQDN:
        - `http://ca.stackadfslab.com/crl/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl`
        - `C:\inetpub\wwwroot\crl\<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl`
        - `http://ca.stackadfslab.com/ocsp`

        ![caExtensions](media/caExtensions1.png)

3. Trigger CRL publication

    - Right click on `Revoked Certificates` and Publish a New CRL:
        ![crlPublish](media/caPublishCrl.png)

4. Import the OCSP Response Signing certificate template:

    - Manage Certificate Templates:
        ![manageCertTemplates](media/managedCertTemplates.png)
    - Allow the CA Computer account to enroll in the `OCSP Response Signing` template:
        ![allowsOcspTemplate](media/ocspCertTemplate.png)
    - Add the OCSP Response Signing template to the CA:
        ![importOcspTemplate](media/caImportOcspTemplate.png)

5. Configure Online Responder Revocation Configuration

    - Launch `ocsp.msc` and retarget to the CA server.
    - Add a Revocation Configuration:
        ![addRevocationConfiguration](media/ocspRevocationConfig1.png)
        ![addRevocationConfiguration](media/ocspRevocationConfig2.png)        
        ![addRevocationConfiguration](media/ocspRevocationConfig3.png)
    
5. Test CRL and OCSP

    - Request a user certificate from the CA by opening `certmgr.msc` and Requesting a New Certificate:
        ![requestUserCert](media/caRequestUserCert.png)

    - Export the newly-generated CA certificate to a file:
        ![exportUserCert](media/caExportUserCert.png)

    - Run command `certutil -f -urlfetch -verify dauser1.cer`
        ![certutilCmd](media/certutilCmd.png)
        
    - The output should show successful CRL and OCSP verification:
        ![successfulCertutil](media/certutilSuccessful.png)

# Create ADFS Certificate Template

1. Create Custom Computer Certificate Template

    - Duplicate the `Computer` Certificate Template:
        ![duplicateComputerCertTemplate](media/caCustomComputerTemplate1.png)

    - Changes the following properties:
        - Compatiblity settings to `Windows Server 2016 / Windows 10`
        - Template display name to `ComputerCustom`
        - Validity period to `2 years`
        - Allow private key to be exported
        - Subject Name - Supply in the request
        - Add the jump server computer accounts to Security and allow to Enroll.
        ![newCertTemplateProperties](media/newCertTemplate1.png)
    
    - Add the new template to the CA:
        ![newCertTemplateCaAdd](media/newCertTemplateCaAdd.png)