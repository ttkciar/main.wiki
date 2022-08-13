Main is a meta-project for managing my other projects.

Main contains no code.  It consists of issues, milestones, notes, and discussions.

I have too many open projects, and need a ticketing system to manage them.  Normally I use CVS as my source versioning system, but since GitHub provides a ticketing system, I'm using GitHub instead.

Lately (as of 2022) I've been running Fossil instances on my primary laptop, which satisfies my needs for non-public projects' wikis and tickets ("issues").  That's been working very well, and I expect to replace this "main" repo with a self-hosted Fossil meta-project eventually.

Projects roughly in priority order (highest priority first):
* OpenSSL modifications: NLFSR RNG wrapper and accordian One Time Pad cipher.
* OpenSSH modifications: Incorporation of OpsenSSL One Time Pad cipher.
* Zacl:  Zacl's A Concurrency Language
* Physics::Ballistics perl modules
* KS-derived perl modules:
   * Text::KVP: Translating key-value pairs to and from hash tables
   * File::Valet: Handy file operations (file locks, find_bin, find_temp, etc)
   * Net::SSH::Safe: Simple, robustness-centric SSH wrapper library
* Parallel::RCVM: A concurrency framework (threads, processes, message-passing)
* Pinkeye: Machine vision for realtime video object tracking
* Sketchup: Developing a markup to wean me off my pen-and-paper notepad habit
* DNS-Archive:  Crawling the IPv4 address space and recording hostnames.  Will build a searchable index eventually.  This ran for a couple of years until Linode shut me down.  I lost a couple months of crawl data when they cut me off.  It upset me enough that I haven't started it up again, yet, but I will.

Most of these are described in [my Wikipedia User page](https://en.wikipedia.org/wiki/User:TTK_Ciar).

Zacl has since been re-imagined as a framework for the D Programming Language.  I'm tracking my work in a private Fossil instance, and will make that public eventually.

Other projects that snuck in here somehow despite not being prioritized:
* free_args: A port of my high-convenience getopt/argparse alternative from perl to python.
* ezargs: A port of my high-convenience getopt/argparse alternative from perl to D.
