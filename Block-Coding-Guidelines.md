# Purpose
A block is meant to be a reusable block of code consisting of markup, styles and script. This means (ideally) - 
1. Everything required for the block to function should reside in the .block file
2. The block should be able to handle multiple instances of itself


## What this means codewise
1. Scope css to the block, so might be helpful to have a container class.
2. If block requires affecting other elements' css, it is better to ask caller to specify the elem selector and then add a class to that elem for the block css to manipulate.
3. The caller can pass options to the block by enclosing the {@|apply} logic in a wrapper that has classes and data-attributes attached.
4. Avoid using general ids in block since the block might not be unique on the page. Use ids based on data passed thru if possible. If id necessary for script, use the caller wrapper's id.
5. Try to keep script inline and simple. Use IIFE to keep things local. If script should be sourced, add a note to the top of block so caller can combo the sources together for performance. In those cases be extra careful while handling multiple instances and check for performance issues.
6. 
