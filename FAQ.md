# Frequently Asked Questions

## Why isn't VTubeStudio/iFacialMocap/etc connecting to VNyan?
Firewall settings can sometimes block VMC connections and messages between VNyan and other apps and trackers. If you are finding that connections are not being made, try going through your firewall settings and adding VNyan to be allowed in inbound outbound connection lists. You will need to manually allow VNyan to receive UDP-messages from the private network profile (and sometimes the public network profile).

To do this you need to start "Windows Defender Firewall with Advanced Security". Go to the inbound-connections and find VNyan. Make sure it's allowed to receive the UDP in private and public (for ARKit tracking) profile like shown in the picture.

If VNyan is not in the list you'll have to click on the "New Rule...". Select Program as the rule type, point it to VNyan.exe. In the profile select Private and possibly Public.


## Why did my props disappear?
VNyan props require exact paths to load. If your VNyan install location has moved or if folder names have changed, this will break the link between all the prop items and their paths and you will need to re-add them. You could also find `settings.json` in [[VNyan's AppData folder|Home#file-system]], open in notepad or your text editor of choice, and change the paths manually.
