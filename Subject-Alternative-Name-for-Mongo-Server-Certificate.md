* Warning received in MongoDB logs:

> Mar 26 12:01:50 rc-predict mongod: {"t":{"$date":"2024-03-26T12:01:50.166-04:00"},"s":"W",  "c":"NETWORK",  "id":551190,  "ctx":"main","msg":"Server certificate has no compatible Subject Alternative Name. This may prevent TLS clients from connecting","tags":["startupWarnings"]}

* Added `Subject Alternative Name` in [openssl.cnf](https://github.com/AMP-SCZ/dpdash/blob/10477aea5e91d4e0ba0474979de17ccf62a23413/singularity/openssl.cnf#L42) as follows:

```cfg
[ server_ca_extensions ]
basicConstraints = CA:false
keyUsage = digitalSignature,keyEncipherment
extendedKeyUsage = 1.3.6.1.5.5.7.3.1
subjectAltName = @alt_names

[alt_names]
DNS = rc-predict.partners.org
```

* Regenerated certificate as:

https://github.com/AMP-SCZ/dpdash/blob/10477aea5e91d4e0ba0474979de17ccf62a23413/singularity/init.sh#L54

* Verified the change as:

```
cd /opt/dpdash/dpstate/ssl/server
openssl x509 -noout -text -in cert.pem
```

```
...
...
                Exponent: 65537 (0x10001)
        X509v3 extensions:
            X509v3 Basic Constraints: 
                CA:TRUE
            X509v3 Key Usage: 
                Certificate Sign, CRL Sign
            X509v3 Subject Alternative Name: 
                DNS:rc-predict.partners.org
...
...
```

---

* References

https://serverfault.com/a/899370

https://serverfault.com/a/215617

https://security.stackexchange.com/a/91556

