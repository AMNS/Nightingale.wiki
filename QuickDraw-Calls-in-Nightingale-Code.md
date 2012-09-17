DRAFT! INCOMPLETE! DRAFT!

THINGS NIGHTINGALE CODE DEPENDS ON QUICKDRAW FOR - DAB, 17 Sept. 2012
------------------------------------------------

Issues:
1. This list is based only on inspection of files in CFilesBoth alphabetically through
	DrawObject, so it's very likely incomplete.
2. For all functions, sample calls are given. But it'd be helpful to have the function
	prototypes as well (or instead of them?): cf. Quickdraw.h and QuickdrawText.h.

Only calls that say "DRAW" can immediately affect what's visible.

* PenNormal()
* PenPat(NGetQDGlobalsBlack())
* PenMode(patXor)
* ForeColor(Voice2Color(doc, p->voice))
* PenSize(1, d2p(thick))
* GetPen(&pt)
* HidePen()

* MoveTo(xpDots, yp)
* Move(stemSpace, 0)
LineTo(r.right-1, r.top-1)							- DRAW line w/ current pen size, color, pattern
Line(d2p(2*dhalfLn), -d2p(4*dhalfLn))				- DRAW line w/ current pen size, color, pattern

SetOrigin(doc->origin.h, doc->origin.v)

FillRect(&segRect, NGetQDGlobalsGray())						- DRAW
PaintRect(&segRect)											- DRAW
FillRoundRect(&segRect, rDiam, rDiam, NGetQDGlobalsGray())	- DRAW
PaintRoundRect(&leftEndRect, ovalWidth, ovalHeight)			- DRAW

EraseRect(&box)												- DRAW background color/pattern(?)
FrameRect(&r)												- DRAW
HiliteRect(&r)												- DRAW

EqualRect(&aRect, &tempR)
InsetRect(&rSub, -1, -1)
OffsetRect(&rSub, xhead-pContext->paper.left, yhead-pContext->paper.top)
PtInRect(dragPt, &sysObjRect)
SectRect(&doc->allSheets,&r,&rem))
SetRect(&doc->growRect,0,0,SCROLLBAR_WIDTH+1,SCROLLBAR_WIDTH+1)
UnionRect(&LinkOBJRECT(pL), &rSub, &LinkOBJRECT(pL))

TextFont(csFont), TextSize(csSize), TextFace(csFace), TextMode(srcOr)
GetPortTxFont(), GetPortTxFace(), GetPortTxSize()
DrawChar(glyph)												- DRAW in current font, size, style, mode
DrawString(str)												- DRAW in current font, size, style, mode
DrawText(thisStr, 0, strlen(thisStr))						- DRAW in current font, size, style, mode
CharWidth(noteChar)

NewRgn()
FillRgn(doc->background,&paperBack)							- DRAW
GetClip(rgnHdl)
ClipRect(&displayBox)
SetClip(rgnHdl)
DragGrayRgn
DrawPicture(pictRsrc,&r)									- DRAW
