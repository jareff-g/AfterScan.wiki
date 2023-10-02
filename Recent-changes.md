* 30th Sep 2023: 
  * Improved frame detection algorithm. Sometimes, when captured frames are quite misaligned, it can happen that part of the hole template is out of the captured frame. To help with these cases the hole template match algorithm is extended so that it will try as well to match separately the upper and lower halves of the template. Once all the matches have been attempted, the one given the highest score will be used for frame repositioning (however, with the latest changes done in ALT-Scann8, this should not bee needed often now).
  *  Created 3 alternatives to handle frames not captured in full:
     * No frame fill: Leave non-captured area empty (back)
     * Fake fill: Use part of the next/previous frame contained in the same capture to fill-in the missing part (not perfect, but better than blank). Please note this option required the cropping to encompass the full height of the film frame, otherwise it wont work.
     * Dumb fill: Just extend till the upper/lower edge the last row of pixels before the empty space

