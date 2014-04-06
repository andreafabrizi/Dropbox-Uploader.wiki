Welcome to the Dropbox-Uploader wiki!

Backup script examples using Dropbox-Uploader:
* [Bash script](https://github.com/andreafabrizi/Dropbox-Uploader/wiki/Simple-backup-script)
* [Python script](https://github.com/andreafabrizi/Dropbox-Uploader/wiki/7zip-and-backup-to-dropbox)


### Making it work on Android:

1. Prerequisites: Android device must be rooted, busybox is required
1. Download curl Android binary from here: http://curl.haxx.se/download.html
1. As root, put curl binary into /system/bin/ and ca-bundle.crt into /system/usr/ and execute `chmod 0755 /system/bin/curl`
1. Put dropbox_uploader.sh into /mnt/sdcard/dropbox_uploader
1. Make changes to dropbox_uploader.sh
 1. Home directory defaults to `/data` in Android, which is non-writable by non-root users, so change `CONFIG_FILE` variable to `/mnt/sdcard/dropbox_uploader/.dropbox_uploader`
 1. Configure `TMP_DIR`, e.g. `/mnt/sdcard/dropbox_uploader/tmp`
 1. curl won't fine ca cert bundle by itself, so point it to the right place via 
`CURL_ACCEPT_CERTIFICATES="--cacert /system/usr/ca-bundle.crt"`
 1. Busybox stat command does not support output formating. As a workaround, file_size function must be changed into
```
function file_size
{
  a=(`stat -t "$1"`)
  echo ${a[1]}
  return
}
```

Finally, dropbox_uploader can be set up by executing "bash /mnt/sdcard/dropbox_uploader/dropbox_uploader.sh" via Android terminal or adb shell as a non-root user.