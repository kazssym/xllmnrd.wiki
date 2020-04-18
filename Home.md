# Introduction

XLLMNRD is an IPv6 [LLMNR][RFC 4795] responder daemon (primarily for GNU/Linux operating systems).
It allows Microsoft Windows clients to get the IPv6 address of a server on the same local network
_without any DNS configuration_ and
effectively complements IPv4-only NetBIOS name resolution provided by [Samba][].

For more information about XLLMNRD, visit the [project home][].

[Project home]: <http://www.vx68k.org/xllmnrd> "The XLLMNRD Project"
[RFC 4795]: http://tools.ietf.org/html/rfc4795 "Link-Local Multicast Name Resolution (LLMNR)"
[Samba]: http://www.samba.org/

[![(Inspecode Report)](https://inspecode.rocro.com/badges/bitbucket.org/kazssym/xllmnrd-git/report?token=OQfFJA7o_9xOkXbj26yg-ffxsWtWpBW5tiR6bzNoXwY&branch=master)](https://inspecode.rocro.com/reports/bitbucket.org/kazssym/xllmnrd-git/branch/master/summary)

# Using this repository

This section describes supplementary information about this repository and its associated services.

## About branches and tags

This repository has the following branches:

* The _default_ branch contains the code that will eventually be released.
  All feature branches that are ready for release will be merged back to this branch.
* release
* feature/\*

## Issue tracking

This project has a [Bountysource][] project page as below.
If you want an issue to be resolved sooner than others, you can post a bounty for it there.

[![Bountysource](https://www.bountysource.com/badge/tracker?tracker_id=404385)](https://www.bountysource.com/trackers/404385-kazssym-xllmnrd?utm_source=404385&utm_medium=shield&utm_campaign=TRACKER_BADGE)

[Bountysource]: <https://www.bountysource.com/>

## Implementation notes

The [Implementation Status](Implementation Status) page describes the standard conformance.

## Links

* [XLLMNRD on Open Hub](https://www.openhub.net/p/xllmnrd).

---

# Leftovers

**Note:** The following contents will be moved to the [new project home][project home].

* [Introduction to xllmnrd](Introduction)
* [About versions](Versions)