VirtualBox related stuff

Disable 3D, USB, etc:
```VBoxManage modifyvm "PPT Converter" --usbehci off --usb off``` 


Configure vrde:
```VBoxManage modifyvm "PPT Converter" --vrdeauthtype "external" --vrdeport 5123```

Run headless:
```VBoxHeadless -s "PPT Converter"```

Check this for autostart, etc:

http://askubuntu.com/questions/57220/start-vboxheadless-vm-at-startup


