# template-kitchen
A modular way to build website templates on Squarespace platform, by using template partials as self contained plugins.

Basic Concept
=============
The basic components in a website i.e. header, footer, navigation, gallery, pages, etc are usually standalone pieces of code that could ideally be reused across templates. But given the current code structure it tends to be a nightmare extracting that one piece of navigation bar and inserting it into a different template. This usually happens due to a few reasons:

1. **Mismatched less variables** makes it difficult to make the exact same css work in a different template. One possible way to solve this is to redefine variables at the top of every such copied css, or ideally using standardized variable names.

2. **Unscoped css selectors**  makes it more likely that we will forget to copy those styles. Plus sprinkling such general selectors all over the stylesheet (usually to attach multiple selectors to single style block) makes it difficult copying the exact styles you need. Scoping all selectors and putting them in a single place is one way to solve this. Make it even easier and separate each component's css into its own file.

3. **Multiple if-else** logic in site.region makes it difficult to find the exact markup to copy. It's difficult to get rid of the if-else logic (given lack of alternatives), so might be easier to just move the markup to its own template partial (like we do navigation.block). That way you could even reuse the same template partial in different if-else blocks.

4. **Duplicating markup** across files, for features like pagination is another issue that some developers try to solve by stuffing all the markup into site.region. Template partials could be used instead.

5. **Centralized javascript** makes it difficult to extract the parts we need. Ideally, each component should have its own script which preferably loads only when the component is needed. One way is to hardcode the script in the component.block file (makes for faster loading), or if the script is too big then put the script reference tag in the block file.

Putting all this together you could have a pretty powerful way of reusing code, by essentially placing all the reusable stuff into .block files and having its complimentary .less file. Add some more standardization, and it might even be possible to think of the .blocks as plugins that work as soon as you drop them in.