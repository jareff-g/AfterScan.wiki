* 8th Oct 2023:
  * UI Cleanup done: Some minor changes to have the UI more organized. Also a couple of bugs fixed (cropping aspect ratio not honored it checkbox not selected just before editing, still some popup appearing during batch mode)
* 30th Sep 2023: 
  * Improved frame detection algorithm. Sometimes, when captured frames are quite misaligned, it can happen that part of the hole template is out of the captured frame. To help with these cases the hole template match algorithm is extended so that it will try as well to match separately the upper and lower halves of the template. Once all the matches have been attempted, the one given the highest score will be used for frame repositioning (however, with the latest changes done in ALT-Scann8, this should not bee needed often now).
  *  Created 3 alternatives to handle frames not captured in full:
     * No frame fill: Leave non-captured area empty (back)
     * Fake fill: Use part of the next/previous frame contained in the same capture to fill-in the missing part (not perfect, but better than blank). Please note this option required the cropping to encompass the full height of the film frame, otherwise it wont work.
     * Dumb fill: Just extend till the upper/lower edge the last row of pixels before the empty space
* 29th Sep 2023: Some improvements to batch job handling:
  * Items in batch job can now be loaded in the main UI (using return key, or mouse double click)
  * If saving an item with the same name, you are given the choice to overwrite the existing one (so with the previous point, you can now edit items in batch job list).
  * It is now possible to use the keyboard to delete ('D' key') or rerun ('R' key) jobs in the list

