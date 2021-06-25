If your DPdash instance has been running for more than a year, and you suddenly begin to see DPimport errors like this:
```
pymongo.errors.ServerSelectionTimeoutError: SSL handshake failed: [hostname]:27017: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed (_ssl.c:618)
```
or any manner of DPdash authentication errors, your self-signed SSL certificates may have reached their expiry date.

> Note: the following commands must be done _outside_ of the Singularity container

To check expiry dates, you may try the following.

```sh
cd dpdash/singularity
source ./loadenv.sh
openssl x509 -enddate -noout -in ${state}/ssl/client/cert.pem
```

If the date that appears following `notAfter=` is earlier than the current date, then your certificates have expired. You may regenerate them with the following script (in the `dpdash/singularity` directory):

```sh
./renewssl.sh
```