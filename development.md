Development
-----------

Target environment(s)		
====================================
* Required: MacOS Snow Leopard, Lion, and Mountain Lion (10.6 - 10.8), Intel only (32 or 64 bit)
* Desirable: iPad, iOS ?? (Yes, we should leave the door open for ARM/iOS -chirgwin)

OS Version Port: Lion vs. Mountain Lion
=======================================
* Skip Lion (10.7) and go straight to Mountain Lion (v10.8) (with backwards down to 10.6) 

Music Fonts
===========
* Briard is the only officially and fully supported notation font. Rationale: intellectual property issues with Sonata; BlueNotz is less appropriate for most users we care about (e.g., us :-) )
* Support for other notation fonts -- at least Sonata and BlueNotz -- is desirable

Development Environment
=======================
* Xcode. Initially, 4.2 is preferred; 3.2 should be okay too, though projects probably aren't backwards compatible (are they?)

Graphics toolkit (C++)
======================
* Candidates: [Cairo](http://cairographics.org/), QT, GTK, JUCE, emd; others? 

TO DO
=====
* This should be broken down into finer granularity/detail and github issues opened
* Move away from MacOS 10.4 SDK / Carbon / Rosetta.
* Eliminate deprecation warnings.

