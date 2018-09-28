To prevent you from having to enter the IP of your box every time, you can also set an address in your host file that always points to that IP. You can do these like this.
1. Go to `C:\Windows\System32\drivers\etc`
2. Open the `hosts` file in adminstration mode of your editor of your choice. (Like notepad++)
3. Add at the end of the file `192.168.10.11` (or your choosen ip in the Vagrantfile) tab(thing above shift) `hostname.test`. (Please change hostname to your preferd hostname)
4. Save the file.
5. Now you the hostname resolves to the ip.