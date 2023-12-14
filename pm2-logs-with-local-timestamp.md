Use:

> ./node_modules/pm2/bin/pm2 logs --timestamp "DD/MMM/YYYY HH:mm"

within Singularity container for debugging purposes. No need to modify `package.json` [line](https://github.com/AMP-SCZ/dpdash/blob/962c3e5c1dcb8ed89c2d671f47fe008eab8e362b/package.json#L9) for this timestamp.

Reference: https://github.com/AMP-SCZ/dpdash/issues/40