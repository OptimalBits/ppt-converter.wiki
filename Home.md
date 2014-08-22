VirtualBox related stuff

Disable 3D, USB, etc:
```VBoxManage modifyvm "PPT Converter" --usbehci off --usb off``` 

Configure NAT:

```
VBoxManage modifyvm "PPT Converter" --nic1 nat
```

Forward 9123 to 8080:
```
VBoxManage modifyvm "PPT Converter" --natpf1 "pptconvert,tcp,,9123,,8080"
```

Configure vrde:
```VBoxManage modifyvm "PPT Converter" --vrdeauthtype "external" --vrdeport 5123```

Add a user and password
```
VBoxManage setproperty vrdeauthlibrary VBoxAuthSimple
VBoxManage internalcommands passwordhash "whatever"
Password hash: 7b5f0d7a7720f1ea41d34358b6ecaa264c10b7948d721a5e64eb61079da13d28
VBoxManage setextradata "PPT Converter" "VBoxAuthSimple/users/ppt" 7b5f0d7a7720f1ea41d34358b6ecaa264c10b7948d721a5e64eb61079da13d28


```

```
VBoxManage modifyvm "PPT Converter" --vrdeauthtype external
```


Run headless:
```VBoxHeadless -s "PPT Converter"```

Check this for autostart, etc:

http://askubuntu.com/questions/57220/start-vboxheadless-vm-at-startup


