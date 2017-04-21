21/04/17 - Script now works with Ubuntu 17

21/04/17 - when configuring ssh, now removes setting for 'PasswordAuthentication' . This is to fix an issue on at least one vps providers where ssh access without a public key was denied.

31/01/17 - Updated [.rtorrent.rc](https://github.com/arakasi72/rtinst/blob/master/conf/.rtorrent.rc) file. Config remains the same, but updated to latest syntax based upon rakshasa template https://github.com/rakshasa/rtorrent/wiki/CONFIG-Template

rtorrent download folder changed from ~/rtorrent/downloads to ~/rtorrent/download making it consistent with the .rtorrent.rc template

31/01/17 - Change log started