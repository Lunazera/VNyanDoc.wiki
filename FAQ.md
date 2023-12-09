# Frequently Asked Questions

## Why isn't VTubeStudio/iFacialMocap/etc connecting to VNyan?
Firewall settings can often block connects between VNyan and other apps. If you are finding that connections are not being made, try going through your firewall settings and adding VNyan to be allowed in inbound outbound connection lists.

## Why did my props disappear?
VNyan props require exact paths to load. If your VNyan install location has moved or if folder names have changed, this will break the link between all the prop items and their paths and you will need to re-add them. You could also find `settings.json` in [[VNyan's AppData folder|Home#file-system]], open in notepad or your text editor of choice, and change the paths manually.
