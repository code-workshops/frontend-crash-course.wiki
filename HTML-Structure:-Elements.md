#### HTML Structure: Elements | [W3schools.com](http://www.w3schools.com/html/html_elements.asp)
20 min

Elements are the individual parts of an HTML document. They define the structure of the page. 
http://i.imgur.com/PL0rLJl.png

Some elements are required:
```html
<!DOCTYPE html>
<html>
<head>
  <title>BEST WEBSITE EVERRR</title>
</head>
<body>
  <!-- Contents of the page go here -->
</body>
</html>
```
Nesting Elements

```html
<h1>My Favorite Food</h1>
<p>I love spaghetti. Those wet noodles and topped with my <i>favorite</i> sauce and vegetables are <u>all</u> I need in life. Especially when there's garlic involved! <b>Lots</b> of garlic!</p>

<p>My second favorite food is hotdogs. But that's a super distant second!</p>
```

Display [a reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference) on the screen with a list of HTML elements.

_**Semantics**_ | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Element)

Note how each element is well described by it's name. Paragraphs get the p tag, italics get the i tag. Good mark-up has strong semantics. This makes it easier to read and understand.

Keep that idea in mind as you learn tags. Semantic code is easier to learn.

Vocabulary: DOM, element, hierarchy, web browser, tag 

Think about any word processor you've used such as Microsoft Word. You can make text bold, underlined, big or small, red or blue. If you could see the elements on the words and paragraphs, you'd see the markup looks very similar to what we see with HTML. 

#### Code Along

This should be very deliberate with special attention to explaining each step. Explain what’s happening at each of the steps below:

1. Open [HTML Basics 1](http://codepen.io/Protosac/pen/vNWXRY) 
2. Update it with some elements and content. 
3. Use two new elements: div and p. 

Discussion

- Why can't we see anything within the 'head' tag? 
- Which elements of the DOM are children? Parents? 
  
#### Structure: Inline vs Block Items | [MDN Reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Block-level_elements#Block-level_vs._inline)

These refer to different types of elements. Block elements are elements which always start a new line and occupy the width of it. Inline elements do not.

Demonstration: Show an example of how this works to students.
Practice: Students should test this out for themselves in their editors and browsers.

Questions?

Review the DOM objects and examine them in the browser console. Go over the vocabulary.

Explore: h1, a, span, br, b, i, u, form, input, button, img, nav, footer, header, ul, ol, table, td, tr

Break for personal study time of the newly introduced tags. Use the new tags on the page and see what happens. Make lists of some popular line vs block items.

**Discussion**
1 What's the difference between a block item and a line item?
2 What's inheritance? Why is it important?
3 Show a page hierarchy 5+ elements deep. What is the inheritance here?

These refer to different types of elements. Block elements are elements which always start a new line and occupy the width of it. Inline elements do not.

Demonstration:Show an example of how this works to students.

Practice: Students should test this out for themselves in their editors and browsers.

Questions?
