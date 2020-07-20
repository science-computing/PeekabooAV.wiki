![PeekabooAV-Serverkonzept.png](PeekabooAV-Serverkonzept.png)

## Sizing reference point

Some data about one of our biggest installations:

* Cluster Mode
* 24 instances
* 2 big hardware machines + mysql cluster
  * 48 cores each (2x12 core CPU + Hyperthreading)
  * 256 GB RAM each
  * Peekaboo VM 4GB RAM
  * Windows VM 2GB RAM
  * 24 VMs with Peekaboo
  * 240 Analysis VMs (Cuckoo)
* 5413 Mailboxes
* 20000 Emails / day
  * most of them between 6 and 10h
  * average 2,5 to 3 attachments each
  * some with attachments
  * multipart/alternative
* Cuckoo cleanup every night at 2 am

