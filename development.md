Development
-----------

The main areas of work for bringing Ngale into the 2nd decade of the 21st century --- i.e., running native on Intel processors -- seem to be (these are not necessarily discrete chunks of work):
* Music drawing
* Operating system
* resource file (bundle) elimination
* User interface

(these last two imply redesigning graphics bitmaps for icons, etc.)

More detailed areas of work
-------------------------------------------------------------
* clean up all unreached/uncompiled code
* standardize all C code (and port C++ code in favor of C if possible-- according to github, Nightingale is 89.1% C and only 4.1% C++ as of this writing)
* think through possible incompatibilities (endian issues, for example)

Target environment(s)		
---------------------
* Required: MacOS Snow Leopard, Lion, and Mountain Lion (10.6 - 10.8), Intel only (32 or 64 bit)
* Desirable: iPad, iOS ?? (Yes, we should leave the door open for ARM/iOS -chirgwin)

OS Version Port: Lion vs. Mountain Lion
---------------------------------------
* Skip Lion (10.7) and go straight to Mountain Lion (v10.8) (with backwards down to 10.6) 

Music Fonts
-----------
* Briard is the only officially and fully supported notation font. Rationale: intellectual property issues with Sonata; BlueNotz is less appropriate for most users we care about (e.g., us :-) )
* Support for other notation fonts -- at least Sonata and BlueNotz -- is desirable

Development Environment
-----------------------
* Xcode. Initially, 4.2 is preferred; 3.2 should be okay too, though projects probably aren't backwards compatible (are they?)

Graphics toolkit
----------------
Quartz 2D

TO DO
-----
* This should be broken down into finer granularity/detail and github issues opened
* Move away from MacOS 10.4 SDK / Carbon / Rosetta towards MacOS 10.8 / Cocoa 
* Eliminate deprecation warnings.
* Automated testing framework.
* eliminate Resource (rsrc) files in favor of property list (PList, or other plain text file) and bitmap image files.

PUNT
----
__Graphics toolkit (C++, cross-platform, 3rd party)__
* Candidates: [Cairo](http://cairographics.org/), QT, GTK, JUCE, emd; others? 
