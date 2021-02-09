# Reading 11

[SolarwindsMSP: SSD Data Recovery Best Practices](https://www.solarwindsmsp.com/blog/ssd-data-recovery-best-practices)



SSDs use nonvolatile memory chips

However, longevity of SSDs is apparently about the same as HDDs (which goes against what I'd heard, so that's interesting)

- Even if the storage itself is more reliable, perhaps their nature makes them more prone to electrical failures, so that makes up the difference?
- SSD failure is hard to detect (until they happen, I assume). They don't give the same warning signs as HDDs (i.e. weird sounds).
  - They will have an increasing number of "bad blocks"
  - "**Bad block**" symptoms include (this is probably a logic problem, not a hardware one):
    - failures to save, read, and move files
    - active applications crashing
    - prompts to repair the file system
    - steady decline in performance, esp. with large files
  - Run software to search for **physical defects**
    - If it finds physical defects -- backup files and replace the drive
    - If it requires repair but not physical defects are found -- could be an issue with the connector port -- backup files and use disk repair utilities
  - If the computer **crashes while booting** but then works normally, could also be a sign that the SSD is failing
    - Reformatting your drive and re-installing OS could solve the problem for now, but your drive may still be in trouble.
  - Sometimes an **SSD will fail into read only mode**, which is actually quite a convenient way to fail. The drive is most likely corrupted
- If the drive has a logic (rather than physical) problem, then try:
  - Reformat and reinstall
  - Power-cycle the SSD -- especially if the drive became corrupted through power failure -- see article for details
  - Idle in the boot menu -- sit in BIOS
  - Update SSD firmware
  - Update drivers
- The best way to salvage a failing drive is to back-up and replace when it starts to have problems and not wait for total failure.
- Many SSDs use **TRIM**, Advanced Technology Attachment command --this increases performance and service life, but makes recovery harder
  - Notably, TRIM erases data upon deletion, belying normal recovery tools, and means that if the drive fails it may not leave any data ambiently on the device
- All that said, there are specialized tools for recovering data from SSDs, but the best ones are all commercial

Bottom line: it's much cheaper in time and money to monitor the health of your SSDs and backup and replace them before they fail. Data recovery is expensive and unreliable, and represents an unforced failure to prevent a predictable incident.

- Use free software to monitor drive health.
- Buy a new drive with S.M.A.R.T (Self-Monitoring, Analysis, and Reporting Technology) which warns the user of potential failure
- Back-up regularly. Duh



[How to Erase a Hard Drive Using DBAN](https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148)

Darik's Boot And Nuke (DBAN) -- free data destruction!

Has some convenient prepared options to just hit and go, and also extensive specificity, if that's more your thing.

- I'm not going to record these kind of details here. If I need to know them I'll look them up.
- Just know to be **very, very careful and intentional when choosing options**, as some options do not ask for a lot of confirmation or give much warning, and this is a very  destructive tool