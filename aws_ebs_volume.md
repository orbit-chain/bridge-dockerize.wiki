## Console
- modify volume in AWS console

## Linux

```bash
lsblk #find out extended volume
sudo growpart $VOLUME_NAME 1
sudo resize2fs $MOUNT_DEVICE
```

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/recognize-expanded-volume-linux.html