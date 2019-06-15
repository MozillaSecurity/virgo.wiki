# Auto Update

```bash
brew install minio/stable/minio
brew install minio/stable/mc
```

```bash
minio server ~/data/
```

Save the printed `AWS_*` credentials and `Host` information.

```bash
mc config host add electron-builder http://<host>:9000 <key> <secret>
mc mb electron-builder/electron-builder
```

Edit bucket policy at [http://192.168.178.33:9000/minio/electron-builder/](http://192.168.178.33:9000/minio/electron-builder/) to ‘read’.

*configs/electron/builder.js*
```bash
publish: [
  {
    provider: 's3',
    bucket: 'electron-builder',
    endpoint: 'http://192.168.178.33:9000'
  }
]
```

Build production build which gets pushed to Minio S3

```bash
export NODE_ENV=production 
export AWS_ACCESS_KEY_ID=<key>
export AWS_SECRET_ACCESS_KEY=<secret>

rm -rf build
npm run build
npm run release macos64
```

Generate two releases with incremented version numbers. Execute the earliest release. `latest-mac.yml` will point to the newest release when auto update checks for updates.

```bash
.rw-r--r-- 507 posidron 25 May 15:29 latest-mac.yml
.rw-r--r-- 64M posidron 25 May 15:29 virgo-0.1.6-mac.zip
.rw-r--r-- 66M posidron 25 May 15:28 virgo-0.1.6-mac.dmg
.rw-r--r-- 71k posidron 25 May 15:28 virgo-0.1.6-mac.dmg.blockmap
.rw-r--r-- 64M posidron 25 May 11:32 virgo-0.1.7-mac.zip
.rw-r--r-- 66M posidron 25 May 11:32 virgo-0.1.7-mac.dmg
.rw-r--r-- 71k posidron 25 May 11:32 virgo-0.1.7-mac.dmg.blockmap
```


# Debugging

Open the App directly rather than with ‘open Virgo.app’ to see debug messages.

```bash
./build/releases/mac/x64/mac/Virgo.app/Contents/MacOS
```

Electron-Log writes to:

```bash
/Users/$USER/Library/Logs/virgo/log.log # MacOS
```
