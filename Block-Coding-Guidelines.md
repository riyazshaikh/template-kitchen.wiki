# Purpose
A block is meant to be a reusable block of code consisting of markup, styles and script. This means (ideally):
* Everything required for the block to function should be scoped to the .block file
* The block should be able to handle multiple instances of itself


## What this means codewise
1. Scope css to the block, so might be helpful to have a container class.
2. If block requires affecting other elements' css, it is better to ask caller to specify the elem selector and then add a class to that elem for the block css to manipulate.
3. The caller can pass options to the block by enclosing the {@|apply} logic in a wrapper that has classes and data-attributes attached.
4. Avoid using general ids in block since the block might not be unique on the page. Use ids based on data passed thru if possible. If id necessary for script, use the caller wrapper's id.
5. Try to keep script inline and simple. Use IIFE to keep things local. If script should be sourced, add a note at top of block so caller can combo the sources together for performance. In those cases be extra careful while handling multiple instances and check for performance issues.
6. Styles will probably have to be separate in order to utilize standard less variables and mixins. Keep filenames consistent.
7. Block's styles should handle the block's functioning and looks, caller's styles should handle block's positioning in the caller's layout, and site's css should not have any references to the block at all.
8. Blocks that allow for dynamic loading should instruct caller to use anchor tag to specify url to load. That way search engines follow the static link while block loads content dynamically. 
9. A block might consist of just a script. Put instructions in the script on how to set the classes and data attributes to initialize it.