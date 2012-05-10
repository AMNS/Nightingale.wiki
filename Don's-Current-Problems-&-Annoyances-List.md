NGALE X CURRENT ANNOYANCES AND PROBLEMS (from user's view) - Don Byrd, rev. early May 2012

NB: these nearly all occur with "NightingaleDAB" (called "NDAB" below), a version I compiled; I think it's the 5.3.0b5 source code -- at least that's what the About box says. My MacBook is running OS 10.6.x, my G5 10.5.x. I've now seen some of them w/ a version I compiled from the GitHub codebase, v. "" (i.e., no visible chars. in the version shown in the About box).

Relatively serious:

- (NDAB, "") When I open a file, it often forgets its MIDI playback setting, so when I try to play, it either gives the "unable to play score, because a MIDI device isn't selected" error message, or acts as if it's playing for a split second but plays nothing. Setting DLS_MIDI Controller for all parts fixes; but saving and re-opening the file after that changes nothing. This is a well-known, long-standing bug. I think it happens much more (or only?) with files created years ago, regardless of how much they've been edited recently.

- (NDAB, "") Both Sonata and BlueNotz on both my MacBook and G5 fail to display the "ff" dynamic on screen; change the font or double-click the "ff" and change to another dynamic => it appears. Exception: "ff" _is_ visible with Sonata in some very small displayed sizes, e.g., staff size 5 at magnification 38% & 50%. (Maybe with BlueNotz also but I'm not sure.) In every other respect including PostScript printing, "ff" behaves fine! It's no problem in Briard. All other dynamics display OK. David G. sez: "It works as it should in v.5.2.6, i.e. pre 5.3.x. I went as far  back in 5.3 as 5.3.0b4 of September 2008, and the bug was there."

- (NDAB, "") Respacing bug: in some situations, w/ long note on downbeat on one voice on a staff, adding note/rest to a 2nd voice on a staff leaves way too much space before it, as if the new note/rest follows the long note (I think). Cf. E.g., open respaceBug_5LTC.ng; in m. 2, insert note in voice 2 on bottom staff => adds lots of space before it. More info is in Don's NgaleDevelopmentLog.txt.

- (New in "", BUT an early OS X version had a _very_ similar problem!) Launch built Ngale on DAB's MacBook => computer seems to be hung for a very long time -- several minutes; then it gradually unfreezes until all is fine, taking a total of up to 10 min.! Is this due to launching Rosetta? That seems unlikely, since I literally haven't seen it in years. For info about  the earlier problem of this kind, see comment of Dec. 2007 in NgaleXUserProblems+Annoyances2008.txt, of July 2008 in Ngale_XcodeProblems.txt. More info is in Don's NgaleDevelopmentLog.txt.

Mostly just annoying:

- (NDAB, "") Showing attaching point(s) of symbols isn't as good as it used to be. I'm pretty sure that formerly, double-click various symbols (at least dynamics, slurs, & GRString & GRlyric Graphics) & hold mouse button formerly => showed attachment point(s) (via vertical dotted lines, with call to HiliteAttPoints (or possibly HiliteInsertNode?)); anyway, I want it to! Currently, it does only for Graphics _after_ you release button on double-click, while the resulting dialog is on screen: that's OK -- and quite possibly what it's always done for Graphics. In fact, now that double-clicking dynamics brings up an edit dialog, it could do the same thing.

- (NDAB, "") High-quality (PostScript) printing is STILL very clumsy. In about July '08, someone suggested a simple improvement, I forget what; David objected on some grounds I thought were very weak, I forget what :-) .

- (NDAB) The default window size is ridiculously narrow on my 20-in. monitor.

- (NDAB, "") On my G5 & MacBook, the palette is sometimes positioned so its top is _under_ the menu bar, and I can't move it since the drag region is entirely under the menu bar! I think opening a file (even a New one) _usually_ fixes, so may not be serious. 

- (NDAB) When I Save (not Save as) a file, often says "Can't write blah blah: file is already open". ??

