DPdash web interface allows uploading a JSON config file but not download. Nonetheless, you can download one in the server backend.

```bash
export state=""
export MONGO_PASS=""
export GODEBUG=x509ignoreCN=0
```

> mongoexport --ssl --sslCAFile=$state/ssl/ca/cacert.pem --sslPEMKeyFile=$state/ssl/mongo_client.pem --uri="mongodb://dpdash:$MONGO_PASS@\`hostname\`:27017/dpdmongo?authSource=admin" --collection=configs --query='{"name":"config_name"}' --out=/tmp/config_name.json

Replace `config_name` with the name of the configuration from `/Configure` tab of DPdash web interface.

---

Now comes the manual adjustment necessary before you are able to re-upload it. You must modify `config_name.json` according to the schema described [here](https://github.com/AMP-SCZ/dpdash/wiki/Configuration-schema). In bare minimum, you must strip off the `_id, owner, type, readers, created` fields. The `config` field requires mandatory adjustment as shown [here](https://github.com/AMP-SCZ/utility/blob/007409c5aaed86a140697cdfd787129ea168e488/_download_config.py#L8). 

---

The above two-step process has been streamlined in [download_config.sh](https://github.com/AMP-SCZ/utility/blob/007409c5aaed86a140697cdfd787129ea168e488/_download_config.py)