Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Install the latest PowerShell for new features and improvements! https://aka.ms/PSWindows

PS C:\Users\LENOVO> ls ~/.ssh


    Directory: C:\Users\LENOVO\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        16-09-2025     20:36             92 known_hosts


PS C:\Users\LENOVO> ssh-keygen -t ed25519 -C "clickmart-linode"
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\LENOVO/.ssh/id_ed25519):
PS C:\Users\LENOVO> ssh-keygen -t ed25519 -C "practice-linode"
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\LENOVO/.ssh/id_ed25519): \Users\LENOVO/.shh\lionde
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Saving key "\\Users\\LENOVO/.shh\\lionde" failed: No such file or directory
PS C:\Users\LENOVO> ssh-keygen -t ed25519 -C "practice-linode"
Generating public/private ed25519 key pair.
Enter file in which to save the key (C:\Users\LENOVO/.ssh/id_ed25519): \Users\LENOVO/.ssh\lionde
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in \Users\LENOVO/.ssh\lionde
Your public key has been saved in \Users\LENOVO/.ssh\lionde.pub
The key fingerprint is:
SHA256:hNV5y+yd+SkG7fuvzzFFLicYYKmSYeGQ0eDt44zCF0I practice-linode
The key's randomart image is:
+--[ED25519 256]--+
|    +=....oo     |
|   ..++o .+..    |
|  E ..+o.. +..  .|
| .   .o..   +o o |
|  . . o.S  .o.oo+|
| . . = .   ...++.|
|  o o o     o  +.|
|   o         + o+|
|            ..=+=|
+----[SHA256]-----+
PS C:\Users\LENOVO> cd ~/.ssh
PS C:\Users\LENOVO\.ssh> ls


    Directory: C:\Users\LENOVO\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        16-09-2025     20:36             92 known_hosts
-a----        25-01-2026     18:14            411 lionde
-a----        25-01-2026     18:14             98 lionde.pub


PS C:\Users\LENOVO\.ssh> ls


    Directory: C:\Users\LENOVO\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        16-09-2025     20:36             92 known_hosts
-a----        25-01-2026     18:14            411 lionde
-a----        25-01-2026     18:14             98 lionde.pub


PS C:\Users\LENOVO\.ssh> cd ~/.ssh
PS C:\Users\LENOVO\.ssh> ls


    Directory: C:\Users\LENOVO\.ssh


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
-a----        16-09-2025     20:36             92 known_hosts
-a----        25-01-2026     18:14            411 lionde
-a----        25-01-2026     18:14             98 lionde.pub


PS C:\Users\LENOVO\.ssh> cat linode.pub
cat : Cannot find path 'C:\Users\LENOVO\.ssh\linode.pub' because it does not exist.
At line:1 char:1
+ cat linode.pub
+ ~~~~~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (C:\Users\LENOVO\.ssh\linode.pub:String) [Get-Content], ItemNotFoundExce
   ption
    + FullyQualifiedErrorId : PathNotFound,Microsoft.PowerShell.Commands.GetContentCommand

PS C:\Users\LENOVO\.ssh> cat lionde.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAjIifgXrCxgjk/FGF6TOIw4qpxhVIkVnriup7KJsvKq practice-linode
PS C:\Users\LENOVO\.ssh> ^C
PS C:\Users\LENOVO\.ssh> cat lionde.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIAjIifgXrCxgjk/FGF6TOIw4qpxhVIkVnriup7KJsvKq practice-linode
PS C:\Users\LENOVO\.ssh>