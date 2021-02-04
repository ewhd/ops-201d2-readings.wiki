# Reading 10

[Source](https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html)



**Veeam** is apparently a cool program, which does many cool things. The most important of which for this article are:

- **VeeamZIP** -- creates an ad-hoc backup of a running VM, which means you can *copy a backup to another host without having to power down the original*
  - Just specify the VM to backup and the target location
  - Resulting backup is about half the size of the running VM
- **Powerful and flexible restores** -- "Supports a number of recovery scenarios, including recovery of an entire VM, guest OS files and individual application items"
  - Restore VM files (like .vmdk) from a backup without extracting the whole VM
  - Other cool things which I don't completely understand, but sound useful in the right context
    - The power here seems to be similar: retrieve parts of a compressed, backed-up VM without extracting the whole
- **Quick Migration (VMware)** - migrate a live VM between hosts with minimal downtime and without a bunch of other tools or infrastructure 
  - Works through slow or high-latency connections which cause problems for the built-in migration tools of virtual machine hosting software

