## Reading07



[Source1](https://techthoughts.info/ps1-should-you-learn-powershell/)

Powershell is a command line interface and also a scripting language, built on .NET

PowerShell tasks are generally performed using cmdlets, which perform simple or very complex tasks -- _is this just a fancy name for a script/program?_

As a scripting language, PowerShell is used to _do things_ more than it is used to _create things_. As such it is used in IT more than development.

Bash vs PowerShell:

- Bash passes output and input as plaintext, easily passing info to the next program
- PowerShell is a complete scripting environment, allowing its scripts to pass data objects structures between commands

Both "pipe" (|) to pass to the next script/cmdlet. Bash moves text, and PS moved objects



[Source2](https://www.theregister.com/2019/02/26/malware_ibm_powershell/)

"A company's internal network, once compromised, is now more likely to be ransacked by automated scripts than a piece of malware."

"The X-Force report notes that misconfiguration incidents – instances where databases and storage buckets were left exposed to the public-facing internet – were also up 20 per cent from last year and accounted for 43 per cent of all of the exposed records X-Force tracked last year."

"Last year, IBM found that 29 per cent of the attacks it analyzed were phishing attacks, and 45 per cent of those were targeted attacks on specific employees, something X-Force terms the business email compromise."



[Source3](https://www.youtube.com/watch?v=fe5Mbszdu9M&ab_channel=Symantec)

"Living off the land" -- taking advantage of common tools within the target network

That makes them really hard to identify, cause it looks like normal traffic, and also pretty easy to execute

A typical PowerShell attack looks something like this:

- Attacker using a phishing email with a bogus .docx attachment
- When opened, the target is prompted to enable macros in the document
- But that macro execute a PowerShell script which gets up to no good

