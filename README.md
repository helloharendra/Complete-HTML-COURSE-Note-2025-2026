# Complete-HTML-COURSE-Note-2025-2026

1. Introduction to HTML
HTML (HyperText Markup Language) is the standard markup language used to create webpages.
 HTML is not a programming language. It is a markup language → it uses tags to describe content.
What HTML Does:
Defines structure of a webpage


Tells browser how to display content


Works with CSS (for design) and JavaScript (for interactivity)



 History of HTML

 The Beginning
1989 → Tim BernersLee (a British scientist at CERN) proposed a system for sharing documents → World Wide Web.


1991 → Tim BernersLee created the first version of HTML (18 tags only).



 Early Versions
Year
Version
Description
1993
HTML+
Drafted by Dave Raggett – planned to add forms and tables.
1995
HTML 2.0
First official standard by IETF. Included basic structure, forms, and inline images.
1997
HTML 3.2
W3C standardized it. Added tables, applets, scripting with JavaScript.
1999
HTML 4.01
Became widely used. Added support for CSS, better forms, accessibility improvements.


 XHTML Era
Year
Version
Description
2000
XHTML 1.0
Reformulated HTML 4.01 to follow XML rules (stricter syntax).
2001–2006
XHTML 1.1 & 2.0
Tried to make the web more XMLbased, but adoption was low. Developers found it too strict.


 HTML5 Revolution
Year
Version
Description
2004
WHATWG formed
A group of major browser companies (Apple, Mozilla, Opera) wanted a more practical standard.
2008
HTML5 Draft
Introduced new elements like <video>, <audio>, <canvas>, <header>, <footer>.
2014
HTML5 Finalized
Official recommendation by W3C. Made the web interactive, multimediaready, mobilefriendly.
2016–2017
HTML 5.1 / 5.2
Updates with minor improvements.


 HTML Today
HTML is a living standard (constantly updated by WHATWG).


It supports:


Responsive design (mobilefriendly pages)


Multimedia (audio, video, canvas, SVG)


APIs (Geolocation, Web Storage, Drag & Drop, etc.)


Accessibility for all users



 Summary Timeline
1989 – WWW invented by Tim BernersLee


1991 – First HTML created (18 tags)


1993 – HTML+ (draft)


1995 – HTML 2.0


1997 – HTML 3.2 (by W3C)


1999 – HTML 4.01


2000 – XHTML 1.0


2008 – HTML5 Draft (WHATWG)


2014 – HTML5 W3C Recommendation


Now – HTML5 (Living Standard by WHATWG)



2. A Simple HTML Document
<!DOCTYPE html>
<html>
<head>
  <title>Page Title</title>
</head>
<body>

  <h1>My First Heading</h1>
  <p>My first paragraph.</p>

</body>
</html>

Example Explained:
<!DOCTYPE html> → Declares HTML5 document type


<html> → Root element of the webpage


<head> → Contains info like <title>, <meta>, <style> (not displayed directly)


<title> → Title shown in browser tab


<body> → Contains visible content


<h1> → Heading


<p> → Paragraph



3. What is an HTML Element?
An HTML element consists of:
<starttag> Content </endtag>

Example:
<h1>My Heading</h1>
<p>My Paragraph</p>

Start tag
Content
End tag
<h1>
My Heading
</h1>
<p>
My Paragraph
</p>

⚡ Some elements like <br>, <hr>, <img> are empty tags (no end tag).

4. HTML Text & Formatting
<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<p>This is a <b>bold</b> word and an <i>italic</i> word.</p>
<p>H<sub>2</sub>O and x<sup>2</sup></p>
<mark>Highlighted Text</mark>

 <h1> to <h6> → Headings
 <p> → Paragraph
 <b> / <strong> → Bold
 <i> / <em> → Italics
 <u> → Underline
 <mark> → Highlight text
 <sup> → Superscript
 <sub> → Subscript
 <del> → Deleted text (strikethrough)
 <ins> → Inserted text

5. Links & Images
<a href="https://google.com" target="_blank">Go to Google</a>
<br>
<img src="photo.jpg" alt="My Photo" width="200">

<a> → Hyperlink
href → URL


target="_blank" → Opens in new tab


<img> → Image
src → Image path


alt → Alternative text (important for accessibility)



6. Lists
<h3>Unordered List:</h3>
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

<h3>Ordered List:</h3>
<ol>
  <li>First</li>
  <li>Second</li>
</ol>

<h3>Description List:</h3>
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language</dd>
</dl>

<ul> → Bulleted list
 <ol> → Numbered list
 <li> → List item
 <dl> → Description list
 <dt> → Term
 <dd> → Definition

7. Tables
<table border="1">
  <caption>Student Marks</caption>
  <thead>
    <tr>
      <th>Name</th>
      <th>Marks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Amit</td>
      <td>90</td>
    </tr>
    <tr>
      <td>Priya</td>
      <td>85</td>
    </tr>
  </tbody>
</table>

<table> → Table
 <tr> → Row
 <td> → Cell
 <th> → Header cell
 <caption> → Table title
 <thead>, <tbody>, <tfoot> → Structure tables

8. Forms & Inputs
<html>
<head><title>Naya Prayog Technology</title></head>
<body>


<h3>Student Registration Form</h3>


<form >


<label >Name</label>
<input type="text"><br><br>
<label >Email</label>
<input type="email"> <br><br>


<label >Password</label>
<input type="password"> <br><br>


<label >Contact</label>
<input type="tel"><br><br>


<label >Age</label>
<input type="number"><br><br>


<label >Address</label><br><br>
<textarea  rows="5" cols="30"></textarea><br><br>


<label >AAdhaar</label>
<input type="number"><br><br>


<label >DOB</label>
<input type="date"> <br><br>


<label >Mark Sheet</label>
<input type="file"> <br><br>


<label >Photo</label>
<input type="file"> <br><br>


<label>Father Name</label>
<input type="text"><br><br>


<label >Mother Name</label>
<input type="text"><br><br>


<label >Course</label>
<select >
   <option >html</option>
   <option >css</option>
   <option >Java Script</option>
</select><br><br>


<label >Gender</label><br><br>


<input type="radio"><label >Male</label>
<input type="radio"><label >Female</label>
<br><br>
<input type="submit">
</form>
</body>
</html>


 <form> → Form container
 <input> → Text, email, checkbox, radio, etc.
 <textarea> → Multiline input
 <button> → Button
 <select> + <option> → Dropdown
 <fieldset> + <legend> → Group fields
 <datalist> → Suggested values
 <output> → Result of calculation
 <progress> → Progress bar
 <meter> → Measurement scale

9. Media (Images, Audio, Video)
<img src="pic.jpg" alt=”nature image" width="200"></img>

<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>

<video width="320" height="240" controls>
  <source src="/videos/movie.mp4" type="video/mp4">
</video>

<audio> → Embed sound
 <video> → Embed video
 <source> → Media file
 <track> → Subtitles/captions

10. Semantic Layout

<header>
  <h1>My Website</h1>
</header>

<nav>
  <a href="#">Home</a> | <a href="#">About</a>
</nav>

<main>
  <article>
    <h2>Blog Post</h2>
    <p>This is a blog article.</p>
  </article>
  
  <aside>
    <p>Sidebar info or ads.</p>
  </aside>
</main>

<footer>
  <p>Copyright © 2025</p>
</footer>

<header> → Top section
 <footer> → Bottom section
 <nav> → Navigation bar
 <article> → Blog/article
 <section> → Content section
 <aside> → Sidebar
 <main> → Main content

🔹 11. Special Elements
<details>
  <summary>Click to Expand</summary>
  <p>Hidden content here.</p>
</details>

<dialog open>
  <p>This is a dialog box!  </p>
</dialog>

<details> + <summary> → Expand/Collapse
 <dialog> → Popup dialog box

🔹 12. Graphics
<canvas id="myCanvas" width="200" height="100" style="border:1px solid black;"></canvas>

<svg width="100" height="100">
  <circle cx="50" cy="50" r="40" stroke="black" fill="red" />
</svg>

 <canvas> → Draw graphics with JavaScript
 <svg> → Vector graphics (shapes, drawings)

13. Web Components
<template>
  <p>This content is hidden until used.</p>
</template>

<slot></slot>

 <template> → Hidden content for later use
 <slot> → Placeholder inside components

14. HTML Document Structure & Metadata  WHY WE USE THESE TAGS(Revised)
 Document Structure Elements:
<!DOCTYPE> 
 WHY: Tells the browser which version of HTML you're using
 PURPOSE: Ensures the browser renders your page correctly without "quirks mode"
 EXAMPLE: 
<!DOCTYPE html> tells browser "This is HTML5  use modern standards"
<html>
 WHY: Wraps ALL content on your page
 PURPOSE: Root container that tells browser "everything inside is HTML"
 ATTRIBUTE: lang="en" helps screen readers pronounce words correctly
 

EXAMPLE:
html
<html lang="en">
<! All your HTML content goes here >
</html>
<head>
 WHY: Contains "behind the scenes" information
 PURPOSE: Stores metadata that doesn't display on page but is crucial for:
   Search engines (SEO)
   Browser behavior
   Linking external files
 IMPORTANT: Nothing in <head> is visible to users (except <title> in browser tab)
 EXAMPLE:
html
<head>
    <meta charset="UTF8">
    <title>My Website</title>
</head>
<body>
 WHY: Contains everything users actually see
 PURPOSE: All visible content  text, images, buttons, etc.
 EXAMPLE:
html
<body>
    <h1>Welcome to My Site</h1>
    <p>This is visible content.</p>
</body>
 Metadata Elements  WHY THEY MATTER:
<title>
 WHY: Appears in browser tab and search results
 PURPOSE: Helps users identify your page when they have multiple tabs open
 SEO IMPACT: Google uses this as the main link in search results
 EXAMPLE:
html
<title>My Awesome Website  Home Page</title>
<meta charset="UTF8">
 WHY: Defines character encoding
 PURPOSE: Ensures special characters (like é, ñ, 中文) display correctly
 WHAT HAPPENS WITHOUT IT: Your page might show � instead of proper characters
 EXAMPLE:
html
<meta charset="UTF8">
<meta name="viewport">
 WHY: Makes website mobilefriendly
 PURPOSE: Controls how page displays on different screen sizes
 BREAKDOWN: 
   width=devicewidth → Uses device's screen width
   initialscale=1.0 → No zoom applied initially
 EXAMPLE:
html
<meta name="viewport" content="width=devicewidth, initialscale=1.0">
<link>
 WHY: Connects external resources
 PURPOSE: Separates content (HTML) from presentation (CSS)
 BENEFIT: One CSS file can style multiple HTML pages
 EXAMPLE:
html
<link rel="stylesheet" href="styles.css">
<link rel="icon" href="favicon.ico">


<style>
 WHY: For CSS that's specific to one page
 PURPOSE: Small styling that doesn't need separate file
 WHEN TO USE: Quick fixes or pagespecific styles
 EXAMPLE:
html
<style>
    body { 
        fontfamily: Arial, sansserif;
        margin: 20px;
    }
</style>
<base>
 WHY: Sets default URL for all links
 PURPOSE: If all your links start with same URL, <base> saves typing
 EXAMPLE: <base href="https://mysite.com/"> makes <a href="about"> go to "https://mysite.com/about"
 EXAMPLE:
html
<base href="https://www.nayaprayog.com/">
<! Now this link goes to https://www.nayaprayog.com/products >
<a href="products">Products</a>




 15. Text Formatting & Semantic Tags  WHY USE SEMANTIC TAGS?

 Text Formatting  VISUAL vs SEMANTIC:
<strong> vs <b>
 <b> → Just makes text bold (visual only)
 <strong> → Makes text bold AND tells screen readers "this is important"
 WHY USE <strong>: Better accessibility and SEO
 EXAMPLE:
html
<p>This is <b>visually bold</b> text.</p>
<p>This is <strong>semantically important</strong> text.</p>
<em> vs <i>
 <i> → Just makes text italic (visual only)
 <em> → Makes text italic AND adds emphasis for screen readers
 EXAMPLE: "I <em>really</em> mean it"  screen reader changes tone
 EXAMPLE:
html
<p>The <i>term</i> is in italics.</p>
<p>You <em>must</em> complete this step.</p>
<mark>
 WHY: Highlights text like a yellow marker
 USE CASE: Drawing attention to important parts, like search results
 EXAMPLE:
html
<p>Search results for <mark>HTML tutorial</mark>:</p>
<small>
 WHY: For fine print, disclaimers, copyright
 PURPOSE: Visually smaller but still readable
 EXAMPLE:
html
<p><small>Copyright 2024 My Company. All rights reserved.</small></p>
<del> and <ins>
 WHY: Shows document revisions
 REAL WORLD USE: 
   Price changes: <del>$100</del> <ins>$80</ins>
   Editing documents
   Showing what was removed/added
 EXAMPLE:
html
<p>Price: <del>$100</del> <ins>$80</ins></p>
<p>Meeting on <del>Monday</del> <ins>Tuesday</ins></p>
Semantic Text Elements  WHY THEY MATTER:
<code>
 WHY: Distinguishes code from normal text
 BROWSER: Usually displays in monospace font
 USE: When mentioning function names, code snippets inline
 EXAMPLE:
html
<p>Use the <code>console.log()</code> function for debugging.</p>
<pre>
 WHY: Preserves whitespace and line breaks
 PROBLEM SOLVED: Normal HTML collapses multiple spaces into one
 PERFECT FOR: Code blocks, ASCII art, formatted text
 EXAMPLE:
html
<pre>
    function hello() {
        console.log("Hello World");
        return true;
    }
</pre>
<kbd>
 WHY: Shows keyboard keys users should press
 VISUAL: Usually appears in monospace with border
 EXAMPLE: "Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save"
 EXAMPLE:
html
<p>Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save your work.</p>
<samp>
 WHY: Shows sample output from programs
 USE CASE: Displaying what a program would print
 EXAMPLE: "The program outputs: <samp>Hello World</samp>"
 EXAMPLE:
html
<p>After installation, you should see: <samp>Setup complete successfully</samp></p>
<var>
 WHY: Represents variables in math/code
 VISUAL: Usually italic
 EXAMPLE: "The variable <var>x</var> represents..."
 EXAMPLE:
html
<p>Solve for <var>x</var> in the equation: <var>a</var> + <var>x</var> = <var>b</var></p>
<cite>
 WHY: References creative works
 USE: Books, movies, songs, paintings
 SEO BENEFIT: Helps search engines understand references
 EXAMPLE:
html
<p>From the book <cite>The Great Gatsby</cite> by F. Scott Fitzgerald</p>
<dfn>
 WHY: Marks the defining instance of a term
 USE: When you first define a term in text
 EXAMPLE: "A <dfn>website</dfn> is a collection of web pages..."
 EXAMPLE:
html
<p>A <dfn>web browser</dfn> is software used to access the internet.</p>
<abbr>
 WHY: Explains abbreviations
 ATTRIBUTE: title shows full form on hover
 ACCESSIBILITY: Screen readers read the full form
 EXAMPLE: <abbr title="HyperText Markup Language">HTML</abbr>
 EXAMPLE:
html
<p>Learn <abbr title="HyperText Markup Language">HTML</abbr> and 
<abbr title="Cascading Style Sheets">CSS</abbr> for web development.</p>
16. Quotations & Citations  WHY PROPER QUOTING MATTERS
 Quotation Elements:
<blockquote>
 WHY: For long quotations that need visual separation
 VISUAL: Usually indented with margins
 ATTRIBUTE: cite links to source (good for SEO)
 USE CASE: Quotes from books, interviews, other websites
 EXAMPLE:
html
<blockquote cite="https://www.example.com/article">
    <p>The only way to do great work is to love what you do.</p>
</blockquote>
<q>
 WHY: For short, inline quotations
 BROWSER: Automatically adds quotation marks
 BENEFIT: Different languages get correct quote marks automatically
 EXAMPLE:
html
<p>She said, <q>I'll be there by 5 PM</q> before hanging up.</p>
<cite>
 WHY: Properly attributes creative works
 USE: Not for author names, but work titles
 WRONG: <cite>Shakespeare</cite> wrote...
 RIGHT: "Read <cite>Romeo and Juliet</cite> by Shakespeare"
 EXAMPLE:
html
<p>My favorite movie is <cite>The Shawshank Redemption</cite>.</p>



17. Computer Code & Output  WHY SEPARATE TAGS?

 Different Contexts Need Different Tags:

<code>
 CONTEXT: Code mentioned in sentence
 EXAMPLE: "Use the <code>console.log()</code> function for debugging"
 EXAMPLE:
html
<p>Always include the <code><!DOCTYPE html></code> declaration.</p>


<pre> + <code>
 WHY COMBINE: <pre> preserves formatting, <code> identifies as code
 USE CASE: Multiline code blocks
 BENEFIT: Syntax highlighting tools recognize this pattern
 EXAMPLE:
html
<pre><code>
function calculateSum(a, b) {
    let result = a + b;
    return result;
}
</code></pre>


<samp>
 CONTEXT: What the computer displays
 EXAMPLE: "After running the program, you'll see: <samp>Installation complete</samp>"
 EXAMPLE:
html
<p>When the test passes, you'll see: <samp>All tests completed successfully</samp></p>

<kbd>
 CONTEXT: What the user should type/press
 VISUAL CUES: Looks like keyboard keys
 EXAMPLE: "Press <kbd>Enter</kbd> to continue"
 EXAMPLE:
html
<p>To restart, press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Delete</kbd></p>

<var>
 CONTEXT: Placeholders in code/math
 EXAMPLE: "The equation <var>a</var> + <var>b</var> = <var>c</var>"
 EXAMPLE:
html
<p>The formula for area is: <var>A</var> = <var>l</var> × <var>w</var></p>




18. Forms  Advanced Elements  WHY ORGANIZATION MATTERS

 Form Structure Elements:

<fieldset>
 WHY: Groups related form fields visually and semantically
 VISUAL: Draws box around related inputs
 ACCESSIBILITY: Screen readers announce "group" when entering
 USE CASE: Personal info, payment details, preferences
 EXAMPLE:
html
<fieldset>
    <legend>Shipping Address</legend>
    <! address fields go here >
</fieldset>


<legend>
 WHY: Provides title for the fieldset group
 PLACEMENT: Must be first child of <fieldset>
 EXAMPLE: <legend>Contact Information</legend>
 EXAMPLE:
html
<fieldset>
    <legend>Payment Information</legend>
    <label>Card Number: <input type="text"></label>
</fieldset>


<label>
 WHY: Crucial for accessibility and usability
 BENEFITS:
   Clicking label focuses the input
   Screen readers read labels aloud
   Better touch targets on mobile
 PROPER USE: for attribute matches input id
 EXAMPLE:
html
<label for="username">Username:</label>
<input type="text" id="username" name="username">


<datalist>
 WHY: Provides suggestions while allowing custom input
 DIFFERENCE FROM <select>: User can type their own value
 USE CASE: "Choose from common options or type your own"
 CONNECTION: <input list="datalistid">
 EXAMPLE:
html
<label for="browser">Favorite Browser:</label>
<input list="browsers" id="browser" name="browser">
<datalist id="browsers">
    <option value="Chrome">
    <option value="Firefox">
    <option value="Safari">
</datalist>


<optgroup>
 WHY: Organizes long dropdown lists into categories
 VISUAL: Creates nonselectable group headings
 USE CASE: Products by category, countries by continent
 EXAMPLE:
html
<select>
    <optgroup label="Fruits">
        <option>Apple</option>
        <option>Banana</option>
    </optgroup>
    <optgroup label="Vegetables">
        <option>Carrot</option>
        <option>Broccoli</option>
    </optgroup>
</select>


<output>
 WHY: Displays calculation results
 DYNAMIC: Can update automatically via JavaScript
 USE CASE: Calculators, price totals, measurement converters
 EXAMPLE:
html
<form oninput="result.value=parseInt(a.value)+parseInt(b.value)">
    <input type="number" id="a" value="10"> +
    <input type="number" id="b" value="20"> =
    <output name="result" for="a b">30</output>
</form>

19. Form Input Types  WHY SPECIFIC TYPES?

 Input Types and Their Benefits:

type="email"
 WHY: Mobile keyboards show @ button
 VALIDATION: Checks for basic email format
 BROWSER: May suggest saved emails
 EXAMPLE:
html
<label>Email: <input type="email" required></label>
type="password"
 WHY: Masks characters for privacy
 SECURITY: Prevents shoulder surfing
 BROWSER: May offer to save passwords
 EXAMPLE:
html
<label>Password: <input type="password" minlength="8"></label>
type="number"
 WHY: Mobile shows number pad
 FEATURES: Can set min/max values
 VALIDATION: Prevents nonnumber input
 EXAMPLE:
html
<label>Age: <input type="number" min="0" max="120"></label>


type="tel"
 WHY: Mobile shows phone number pad
 USE: Even if not validating, better user experience
 EXAMPLE:
html
<label>Phone: <input type="tel" pattern="[09]{10}"></label>


type="url"
 WHY: Mobile keyboards show .com button
 VALIDATION: Checks for basic URL format
 EXAMPLE:
html
<label>Website: <input type="url" placeholder="https://example.com"></label>
type="date"
 WHY: Native date picker instead of text input
 BENEFITS: 
   No format confusion (MM/DD vs DD/MM)
   Visual calendar
   Consistent across devices
 EXAMPLE:
html
<label>Birthday: <input type="date" min="19000101"></label>


type="time"
 WHY: Native time selector
 BENEFIT: No AM/PM confusion
 EXAMPLE:
html
<label>Meeting Time: <input type="time"></label>


type="color"
 WHY: Native color picker
 USE CASE: Design tools, theme customization
 EXAMPLE:
html
<label>Favorite Color: <input type="color" value="#ff0000"></label>


type="range"
 WHY: Slider for approximate values
 USE CASE: Volume controls, price ranges, ratings
 EXAMPLE:
html
<label>Volume: <input type="range" min="0" max="100" value="50"></label>


type="search"
 WHY: Styled differently (may have clear button)
 BROWSER: May integrate with search history
 EXAMPLE:
html
<label>Search: <input type="search" placeholder="Search..."></label>


type="file"
 WHY: File upload interface
 ATTRIBUTES: Can restrict file types with accept
 EXAMPLE:
html
<label>Upload Photo: <input type="file" accept=".jpg,.png,.gif"></label>

20. Form Attributes & Validation  WHY VALIDATE?

 Form Attributes  User Experience & Data Quality:
required
 WHY: Prevents form submission without crucial fields
 BROWSER: Shows error message automatically
 USE CASE: Email, username, required fields
 EXAMPLE:
html
<label>Email: <input type="email" required></label>


placeholder
 WHY: Shows example format or hint
 IMPORTANT: Not replacement for <label>
 GOOD USE: "e.g., john@example.com"
 BAD USE: Putting field purpose instead of example
 EXAMPLE:
html
<label>Username: <input type="text" placeholder="e.g., john_doe123"></label>


readonly
 WHY: Shows data user can't change
 USE CASE: Order numbers, user IDs, reference numbers
 DIFFERENCE FROM disabled: Readonly fields are submitted with form
 EXAMPLE:
html
<label>Order ID: <input type="text" value="ORD12345" readonly></label>


disabled
 WHY: Temporarily unavailable fields
 USE CASE: Dependent fields, unavailable options
 BEHAVIOR: Not submitted with form, not focusable
 EXAMPLE:
html
<label>Coupon Code: <input type="text" disabled></label>

min/max
 WHY: Prevents invalid number/date ranges
 USE CASE: Age restrictions, date ranges, quantity limits
 BROWSER: Shows native error messages
 EXAMPLE:
html
<label>Quantity: <input type="number" min="1" max="10" value="1"></label>


maxlength
 WHY: Prevents overly long input
 USE CASE: Usernames, codes with character limits
 USER FEEDBACK: Browser may show character count
 EXAMPLE:
html
<label>Username: <input type="text" maxlength="20"></label>


pattern
 WHY: Custom validation with regular expressions
 USE CASE: Specific formats like product codes, phone numbers
 EXAMPLE: pattern="[AZ]{3}[09]{3}" for "ABC123" format
 EXAMPLE:
html
<label>Product Code: <input type="text" pattern="[AZ]{2}[09]{4}"></label>


autocomplete
 WHY: Helps users fill forms faster
 VALUES: "name", "email", "address", "off"
 PRIVACY: Use "off" for sensitive fields like onetime codes
 EXAMPLE:
html
<label>Full Name: <input type="text" autocomplete="name"></label>
<label>Onetime Code: <input type="text" autocomplete="off"></label>


 WHY VALIDATION MATTERS:

1. Better User Experience  Immediate feedback vs server roundtrip
2. Data Quality  Cleaner data in your database
3. Security  First line of defense against malformed input
4. Accessibility  Builtin browser validation works with screen readers
5. Mobile Optimization  Better keyboards and input methods

 RealWorld Example:
html
<form>
    <! Good user experience >
    <label for="email">Email:</label>
    <input type="email" id="email" required 
           placeholder="your@email.com" 
           autocomplete="email">
    
    <! Prevents invalid data >
    <label for="age">Age:</label>
    <input type="number" id="age" min="18" max="100">
    
    <! Custom format validation >
    <label for="productcode">Product Code:</label>
    <input type="text" id="productcode" 
           pattern="[AZ]{2}[09]{4}" 
           title="2 letters followed by 4 numbers">
</form>
Each HTML tag serves specific purposes that improve:
 Accessibility for screen readers
 SEO for search engines  
 User Experience for all visitors
 Data Quality for your applications
 Maintenance for developers

Choosing the right semantic tag isn't just about looks  it's about meaning and functionality!


 🔹 14. HTML Document Structure & Metadata

Document Structure Elements:
 <!DOCTYPE> → Defines document type and version
 <html> → Root element containing entire HTML document
 <head> → Container for metadata, not displayed on page
 <body> → Contains all visible content

Metadata Elements:
 <title> → Sets page title shown in browser tab
 <meta> → Provides page information like charset, viewport, description
 <link> → Links external resources like CSS files
 <style> → Contains internal CSS styles
 <base> → Sets base URL for all relative links

Example:
html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF8">
    <meta name="viewport" content="width=devicewidth, initialscale=1.0">
    <title>My Web Page</title>
    <link rel="stylesheet" href="styles.css">
    <style>
        body { fontfamily: Arial; }
    </style>
</head>
<body>
    <h1>Welcome to My Website</h1>
</body>
</html>


 <head> → Contains page metadata
<meta> → Character set, viewport settings
<title> → Browser tab title
 <link> → External CSS files
 <style> → Internal CSS styles

 🔹 15. Text Formatting & Semantic Tags

Text Formatting:
 <strong> → Important text (semantic bold)
 <em> → Emphasized text (semantic italic)
 <mark> → Highlighted text
 <small> → Smaller text
 <del> → Deleted text
 <ins> → Inserted text

Semantic Text Elements:
 <code> → Computer code
 <pre> → Preformatted text
 <kbd> → Keyboard input
 <samp> → Sample output
 <var> → Variable
 <cite> → Citation
 <dfn> → Definition term
 <abbr> → Abbreviation

Example:
html
<p>This is <strong>important</strong> and <em>emphasized</em> text.</p>
<p>Price: <del>$100</del> <ins>$80</ins></p>
<p>Press <kbd>Ctrl + S</kbd> to save.</p>
<code>console.log("Hello World");</code>
<pre>
function hello() {
    return "Hello World";
}
</pre>
<p><abbr title="HyperText Markup Language">HTML</abbr> is awesome!</p>


 <strong> → Important text
<em> → Emphasized text  
<code> → Code snippets
<pre> → Preformatted text
<abbr> → Abbreviations with title

 🔹 16. Quotations & Citations

Quotation Elements:
 <blockquote> → Blocklevel quotation
 <q> → Inline quotation
 <cite> → Work title citation

Example:
html
<blockquote cite="https://example.com">
    <p>This is a long quotation from an external source.</p>
</blockquote>

<p>He said, <q>This is a short quotation.</q></p>

<p>Read more in <cite>The Great Book</cite> by Author Name.</p>

 <blockquote> → Long quotations
<q> → Short inline quotes
 <cite> → Reference to creative work

 17. Computer Code & Output

Code Elements:
 <code> → Inline code
 <pre> → Block code with formatting
 <samp> → Program output
 <kbd> → Keyboard input
 <var> → Variables

Example:
html
<p>Use <code>console.log()</code> for debugging.</p>

<pre><code>
function calculate(a, b) {
    return a + b;
}
</code></pre>

<p>Output: <samp>Calculation complete</samp></p>
<p>Press <kbd>Enter</kbd> to continue.</p>
<p>Variable <var>x</var> represents the unknown value.</p>


<code> → Code snippets
<pre> → Preserves formatting
<samp> → Sample output
<kbd> → Keyboard keys
18. Forms  Advanced Elements

Form Structure:
 <fieldset> → Groups related form elements
 <legend> → Caption for fieldset
 <label> → Label for input elements
 <datalist> → Predefined options for input
 <optgroup> → Groups options in dropdown
 <output> → Calculation results

Example:
html
<form>
    <fieldset>
        <legend>Personal Information</legend>
        
        <label for="name">Full Name:</label>
        <input type="text" id="name" name="name"><br><br>
        
        <label for="email">Email:</label>
        <input type="email" id="email" name="email"><br><br>
    </fieldset>
    
    <label for="browser">Choose browser:</label>
    <input list="browsers" id="browser" name="browser">
    <datalist id="browsers">
        <option value="Chrome">
        <option value="Firefox">
        <option value="Safari">
    </datalist><br><br>
    
    <label for="course">Select Course:</label>
    <select id="course">
        <optgroup label="Web Development">
            <option>HTML</option>
            <option>CSS</option>
        </optgroup>
        <optgroup label="Programming">
            <option>JavaScript</option>
            <option>Python</option>
        </optgroup>
    </select><br><br>
    
    <input type="submit" value="Register">
</form>


<fieldset> → Groups form elements
<legend> → Fieldset title
<datalist> → Input suggestions
<optgroup> → Groups options

19. Form Input Types

Input Types:
 text → Singleline text
 password → Masked password
 email → Email validation
 number → Numeric input
 tel → Telephone number
 url → Website URL
 date → Date picker
 time → Time input
 file → File upload
 color → Color picker
 range → Slider control
 search → Search field

Example:
html
<form>
    <label>Text: <input type="text"></label><br>
    <label>Password: <input type="password"></label><br>
    <label>Email: <input type="email"></label><br>
    <label>Number: <input type="number" min="1" max="100"></label><br>
    <label>Date: <input type="date"></label><br>
    <label>Time: <input type="time"></label><br>
    <label>Color: <input type="color"></label><br>
    <label>Range: <input type="range" min="0" max="100"></label><br>
    <label>File: <input type="file"></label><br>
    <label>Search: <input type="search"></label><br>
</form>


 type="email" → Email validation
type="date" → Date picker
type="range" → Slider control
type="color" → Color selector

 20. Form Attributes & Validation

Input Attributes:
 required → Mandatory field
 placeholder → Hint text
 readonly → Readonly field
 disabled → Disabled field
 maxlength → Character limit
 min/max → Value range
 pattern → Regex validation
 autocomplete → Autofill suggestions

Example:
html
<form>
    <label>Username (required): 
        <input type="text" required placeholder="Enter username">
    </label><br>
    
    <label>Age (18100): 
        <input type="number" min="18" max="100" value="25">
    </label><br>
    
    <label>Email: 
        <input type="email" autocomplete="email">
    </label><br>
    
    <label>Readonly Field: 
        <input type="text" value="Cannot edit" readonly>
    </label><br>
    
    <label>Disabled Field: 
        <input type="text" value="Disabled" disabled>
    </label><br>
    
    <input type="submit" value="Submit">
</form>


 required → Mandatory field
placeholder → Hint text
readonly → Cannot modify
disabled → Completely disabled

 21. Advanced Tables

Table Structure:
 <colgroup> → Column grouping
 <col> → Individual column
 <thead> → Table header
 <tbody> → Table body
 <tfoot> → Table footer

Example:
html
<table border="1">
    <caption>Employee Salary Details</caption>
    <colgroup>
        <col span="2" style="backgroundcolor:#f2f2f2">
        <col style="backgroundcolor:#e6f7ff">
    </colgroup>
    <thead>
        <tr>
            <th>Name</th>
            <th>Department</th>
            <th>Salary</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>John Doe</td>
            <td>IT</td>
            <td>$5000</td>
        </tr>
        <tr>
            <td>Jane Smith</td>
            <td>HR</td>
            <td>$4500</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">Total</td>
            <td>$9500</td>
        </tr>
    </tfoot>
</table>

 <colgroup> → Groups columns
<thead> → Header content
<tfoot> → Footer content
colspan → Merges columns

 🔹 22. Multimedia  Advanced Features

Audio/Video Attributes:
 controls → Shows player controls
 autoplay → Starts automatically
 loop → Repeats media
 muted → Starts muted
 preload → Preloading options
 poster → Video thumbnail

Example:
html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Your browser does not support audio element.
</audio>

<video width="320" height="240" controls poster="thumbnail.jpg">
    <source src="movie.mp4" type="video/mp4">
    <source src="movie.ogg" type="video/ogg">
    <track src="subtitles_en.vtt" kind="subtitles" srclang="en" label="English">
    Your browser does not support video element.
</video>


 controls → Player controls
poster → Video thumbnail
<track> → Subtitles/captions
Multiple <source> → Fallback formats

 🔹 23. Interactive Elements

Interactive Features:
 <details> → Expandable content
 <summary> → Clickable summary
 <dialog> → Modal dialog box
 <menu> → Command menu
 <menuitem> → Menu items

Example:
html
<details>
    <summary>Click to expand</summary>
    <p>This is hidden content that appears when you click the summary.</p>
    <p>More detailed information goes here.</p>
</details>

<dialog id="myDialog">
    <p>This is a dialog box!</p>
    <button onclick="document.getElementById('myDialog').close()">Close</button>
</dialog>

<button onclick="document.getElementById('myDialog').show()">Open Dialog</button>


<details> → Expandable section
<summary> → Clickable heading
<dialog> → Popup dialog box

 24. Graphics & Vector Images

Canvas Drawing:
 <canvas> → JavaScript drawing area
 getContext() → Drawing methods

SVG Graphics:
 <svg> → Scalable Vector Graphics
 <circle> → Circle shape
 <rect> → Rectangle
 <line> → Line
 <path> → Complex shapes

Example:
html
<canvas id="myCanvas" width="200" height="100" style="border:1px solid black;">
</canvas>

<script>
    var canvas = document.getElementById('myCanvas');
    var ctx = canvas.getContext('2d');
    ctx.fillStyle = 'red';
    ctx.fillRect(10, 10, 100, 50);
</script>

<svg width="100" height="100">
    <circle cx="50" cy="50" r="40" stroke="black" strokewidth="2" fill="red" />
    <rect x="10" y="10" width="80" height="30" fill="blue" />
</svg>


 <canvas> → JavaScript drawing
 <svg> → Vector graphics
 <circle> → Circular shapes
 <rect> → Rectangular shapes

  25. Semantic HTML5 Layout

Semantic Layout Elements:
 <main> → Main content area
 <article> → Independent content
 <section> → Thematic grouping
 <aside> → Sidebar content
 <header> → Introductory content
 <footer> → Closing content
 <nav> → Navigation links
 <figure> → Media with caption
 <figcaption> → Figure caption

Example:
html
<header>
    <h1>Website Title</h1>
    <nav>
        <a href="#home">Home</a> |
        <a href="#about">About</a> |
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>
    <article>
        <h2>Blog Post Title</h2>
        <p>Blog post content goes here...</p>
        <figure>
            <img src="image.jpg" alt="Description">
            <figcaption>Image caption</figcaption>
        </figure>
    </article>
    
    <aside>
        <h3>Related Links</h3>
        <ul>
            <li><a href="#link1">Related Article 1</a></li>
            <li><a href="#link2">Related Article 2</a></li>
        </ul>
    </aside>
</main>

<footer>
    <p>&copy; 2024 My Website. All rights reserved.</p>
    <address>Contact: email@example.com</address>
</footer>


 <main> → Primary content
 <article> → Selfcontained content
 <aside> → Supplementary content
 <figure> → Media with caption

 26. HTML Entities & Special Characters

Common HTML Entities:
 &nbsp; → Nonbreaking space
 &lt; → Less than (<)
 &gt; → Greater than (>)
 &amp; → Ampersand (&)
 &quot; → Double quote (")
 &copy; → Copyright (©)
 &reg; → Registered (®)

Example:
html
<p>Use &lt; and &gt; for HTML tags: &lt;p&gt;paragraph&lt;/p&gt;</p>
<p>Copyright symbol: &copy; 2024</p>
<p>Registered trademark: Company&reg;</p>
<p>Ampersand: Smith &amp; Sons</p>
<p>Quotes: He said &quot;Hello World&quot;</p>
<p>Nonbreaking space: First&nbsp;Last</p>


 &lt; &gt; → HTML tag symbols
 &copy; → Copyright symbol
 &nbsp; → Nonbreaking space
 &amp; → Ampersand character

  27. Deprecated HTML Tags (Legacy)

Obsolete Tags (Do Not Use):
 <acronym> → Use <abbr> instead
 <applet> → Java applets (use JavaScript)
 <basefont> → Font styling (use CSS)
 <big> → Larger text (use CSS)
 <center> → Center alignment (use CSS)
 <font> → Font properties (use CSS)
 <frame> → Frames (use iframes)
 <frameset> → Frame sets (obsolete)
 <noframes> → Noframes content
 <strike> → Strikethrough (use <del>)
 <tt> → Teletype text (use <code>)

Example (for reference only):
html
<! DEPRECATED  DO NOT USE >
<font color="red" size="4">This is red text</font>
<center>This text is centered</center>
<strike>This text is strikethrough</strike>
<big>This text is bigger</big>

<! MODERN EQUIVALENTS >
<p style="color:red; fontsize:1.2em;">This is red text</p>
<p style="textalign:center;">This text is centered</p>
<del>This text is strikethrough</del>
<p style="fontsize:1.2em;">This text is bigger</p>


<font> → Use CSS instead
<center> → Use CSS textalign
<strike> → Use <del> instead
<big> → Use CSS fontsize

 28. Global HTML Attributes

Common Global Attributes:
 id → Unique identifier
 class → CSS class name
 style → Inline CSS
 title → Tooltip text
 lang → Language
 dir → Text direction
 data* → Custom data attributes
 hidden → Hides element
 contenteditable → Makes editable
 spellcheck → Spelling check

Example:
html
<p id="unique" class="highlight" title="Tooltip text">Styled paragraph</p>

<p lang="fr" dir="ltr">Ce texte est en français</p>

<div datauserid="12345" datarole="admin">User data</div>

<p hidden>This is hidden content</p>

<p contenteditable="true" spellcheck="true">You can edit this text</p>


 id → Unique identifier
 class → CSS styling
 data* → Custom data
 contenteditable → Editable content

 29. HTML Validation & Best Practices

HTML Validation Rules:
 Proper nesting of elements
 Closing all required tags
 Using lowercase for tags
 Quoting all attribute values
 Including alt text for images
 Using semantic elements
 Proper document structure

Best Practices:
html
<! GOOD PRACTICE >
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF8">
    <title>Proper Document</title>
</head>
<body>
    <header>
        <h1>Main Heading</h1>
    </header>
    <main>
        <img src="image.jpg" alt="Descriptive text">
        <p>Wellstructured content</p>
    </main>
</body>
</html>

<! BAD PRACTICE >
<HTML>
<HEAD>
<TITLE>Bad Document</TITLE>
</HEAD>
<BODY>
<H1>Main Heading</H1>
<IMG SRC=image.jpg>
<P>Poorly structured content
</BODY>
Proper DOCTYPE declaration
Semantic element usage
Alt text for accessibility
Proper tag closing

 30. HTML5 APIs & Features

HTML5 APIs:
 Geolocation API → Location data
 Web Storage → Local storage
 Canvas API → Graphics drawing
 Drag & Drop → Element dragging
 Web Workers → Background scripts
 ServerSent Events → Realtime updates

Example Usage:
html
<! Geolocation API >
<button onclick="getLocation()">Get Location</button>
<p id="location"></p>

<script>
function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition);
    }
}
function showPosition(position) {
    document.getElementById("location").innerHTML = 
        "Latitude: " + position.coords.latitude + 
        " Longitude: " + position.coords.longitude;
}
</script>

<! Local Storage >
<script>
// Store data
localStorage.setItem("username", "JohnDoe");

// Retrieve data
var user = localStorage.getItem("username");
</script>


 Geolocation → User location
Local Storage → Browser storage
Canvas → Dynamic graphics
Web Workers → Background processing
📚 Summary

This comprehensive HTML guide covers:
 Basic to advanced HTML elements
 Forms and input types
 Multimedia integration
 Semantic web structure
 Graphics and interactivity
 Best practices and validation
 HTML5 APIs and features

Remember: HTML provides structure, CSS handles presentation, and JavaScript adds interactivity to create complete web applications.

Complete HTML Notes  Book Format
14. HTML Document Structure & Metadata

Document Structure Elements:
 <!DOCTYPE> → Defines document type and version
 <html> → Root element containing entire HTML document
 <head> → Container for metadata, not displayed on page
 <body> → Contains all visible content

Metadata Elements:
 <title> → Sets page title shown in browser tab
 <meta> → Provides page information like charset, viewport, description
 <link> → Links external resources like CSS files
 <style> → Contains internal CSS styles
 <base> → Sets base URL for all relative links

Example:
html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF8">
    <meta name="viewport" content="width=devicewidth, initialscale=1.0">
    <title>My Web Page</title>
    <link rel="stylesheet" href="styles.css">
    <style>
        body { fontfamily: Arial; }
    </style>
</head>
<body>
    <h1>Welcome to My Website</h1>
</body>
</html>


 <head> → Contains page metadata
 <meta> → Character set, viewport settings
 <title> → Browser tab title
 <link> → External CSS files
 <style> → Internal CSS styles

 15. Text Formatting & Semantic Tags

Text Formatting:
 <strong> → Important text (semantic bold)
 <em> → Emphasized text (semantic italic)
 <mark> → Highlighted text
 <small> → Smaller text
 <del> → Deleted text
 <ins> → Inserted text

Semantic Text Elements:
 <code> → Computer code
 <pre> → Preformatted text
 <kbd> → Keyboard input
 <samp> → Sample output
 <var> → Variable
 <cite> → Citation
 <dfn> → Definition term
 <abbr> → Abbreviation

Example:
html
<p>This is <strong>important</strong> and <em>emphasized</em> text.</p>
<p>Price: <del>$100</del> <ins>$80</ins></p>
<p>Press <kbd>Ctrl + S</kbd> to save.</p>
<code>console.log("Hello World");</code>
<pre>
function hello() {
    return "Hello World";
}
</pre>
<p><abbr title="HyperText Markup Language">HTML</abbr> is awesome!</p>


 <strong> → Important text
 <em> → Emphasized text  
 <code> → Code snippets
 <pre> → Preformatted text
 <abbr> → Abbreviations with title

 16. Quotations & Citations

Quotation Elements:
 <blockquote> → Blocklevel quotation
 <q> → Inline quotation
 <cite> → Work title citation

Example:
html
<blockquote cite="https://example.com">
    <p>This is a long quotation from an external source.</p>
</blockquote>

<p>He said, <q>This is a short quotation.</q></p>

<p>Read more in <cite>The Great Book</cite> by Author Name.</p>


 <blockquote> → Long quotations
 <q> → Short inline quotes
 <cite> → Reference to creative work

17. Computer Code & Output

Code Elements:
 <code> → Inline code
 <pre> → Block code with formatting
 <samp> → Program output
 <kbd> → Keyboard input
 <var> → Variables

Example:
html
<p>Use <code>console.log()</code> for debugging.</p>

<pre><code>
function calculate(a, b) {
    return a + b;
}
</code></pre>

<p>Output: <samp>Calculation complete</samp></p>
<p>Press <kbd>Enter</kbd> to continue.</p>
<p>Variable <var>x</var> represents the unknown value.</p>


 <code> → Code snippets
 <pre> → Preserves formatting
 <samp> → Sample output
 <kbd> → Keyboard keys
18. Forms  Advanced Elements

Form Structure:
 <fieldset> → Groups related form elements
 <legend> → Caption for fieldset
 <label> → Label for input elements
 <datalist> → Predefined options for input
 <optgroup> → Groups options in dropdown
 <output> → Calculation results

Example:
html
<form>
    <fieldset>
        <legend>Personal Information</legend>
        
        <label for="name">Full Name:</label>
        <input type="text" id="name" name="name"><br><br>
        
        <label for="email">Email:</label>
        <input type="email" id="email" name="email"><br><br>
    </fieldset>
    
    <label for="browser">Choose browser:</label>
    <input list="browsers" id="browser" name="browser">
    <datalist id="browsers">
        <option value="Chrome">
        <option value="Firefox">
        <option value="Safari">
    </datalist><br><br>
    
    <label for="course">Select Course:</label>
    <select id="course">
        <optgroup label="Web Development">
            <option>HTML</option>
            <option>CSS</option>
        </optgroup>
        <optgroup label="Programming">
            <option>JavaScript</option>
            <option>Python</option>
        </optgroup>
    </select><br><br>
    
    <input type="submit" value="Register">
</form>


 <fieldset> → Groups form elements
 <legend> → Fieldset title
 <datalist> → Input suggestions
 <optgroup> → Groups options
19. Form Input Types

Input Types:
 text → Singleline text
 password → Masked password
 email → Email validation
 number → Numeric input
 tel → Telephone number
 url → Website URL
 date → Date picker
 time → Time input
 file → File upload
 color → Color picker
 range → Slider control
 search → Search field

Example:
html
<form>
    <label>Text: <input type="text"></label><br>
    <label>Password: <input type="password"></label><br>
    <label>Email: <input type="email"></label><br>
    <label>Number: <input type="number" min="1" max="100"></label><br>
    <label>Date: <input type="date"></label><br>
    <label>Time: <input type="time"></label><br>
    <label>Color: <input type="color"></label><br>
    <label>Range: <input type="range" min="0" max="100"></label><br>
    <label>File: <input type="file"></label><br>
    <label>Search: <input type="search"></label><br>
</form>
 type="email" → Email validation
 type="date" → Date picker
 type="range" → Slider control
 type="color" → Color selector
20. Form Attributes & Validation

Input Attributes:
 required → Mandatory field
 placeholder → Hint text
 readonly → Readonly field
 disabled → Disabled field
 maxlength → Character limit
 min/max → Value range
 pattern → Regex validation
 autocomplete → Autofill suggestions

Example:
html
<form>
    <label>Username (required): 
        <input type="text" required placeholder="Enter username">
    </label><br>
    
    <label>Age (18100): 
        <input type="number" min="18" max="100" value="25">
    </label><br>
    
    <label>Email: 
        <input type="email" autocomplete="email">
    </label><br>
    
    <label>Readonly Field: 
        <input type="text" value="Cannot edit" readonly>
    </label><br>
    
    <label>Disabled Field: 
        <input type="text" value="Disabled" disabled>
    </label><br>
    
    <input type="submit" value="Submit">
</form>


 required → Mandatory field
placeholder → Hint text
readonly → Cannot modify
disabled → Completely disabled

21. Advanced Tables

Table Structure:
 <colgroup> → Column grouping
 <col> → Individual column
 <thead> → Table header
 <tbody> → Table body
 <tfoot> → Table footer

Example:
html
<table border="1">
    <caption>Employee Salary Details</caption>
    <colgroup>
        <col span="2" style="backgroundcolor:#f2f2f2">
        <col style="backgroundcolor:#e6f7ff">
    </colgroup>
    <thead>
        <tr>
            <th>Name</th>
            <th>Department</th>
            <th>Salary</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>John Doe</td>
            <td>IT</td>
            <td>$5000</td>
        </tr>
        <tr>
            <td>Jane Smith</td>
            <td>HR</td>
            <td>$4500</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">Total</td>
            <td>$9500</td>
        </tr>
    </tfoot>
</table>


<colgroup> → Groups columns
<thead> → Header content
<tfoot> → Footer content
colspan → Merges columns
22. Multimedia  Advanced Features

Audio/Video Attributes:
 controls → Shows player controls
 autoplay → Starts automatically
 loop → Repeats media
 muted → Starts muted
 preload → Preloading options
 poster → Video thumbnail

Example:
html
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Your browser does not support audio element.
</audio>

<video width="320" height="240" controls poster="thumbnail.jpg">
    <source src="movie.mp4" type="video/mp4">
    <source src="movie.ogg" type="video/ogg">
    <track src="subtitles_en.vtt" kind="subtitles" srclang="en" label="English">
    Your browser does not support video element.
</video>


controls → Player controls
poster → Video thumbnail
<track> → Subtitles/captions
Multiple <source> → Fallback formats

 23. Interactive Elements

Interactive Features:
 <details> → Expandable content
 <summary> → Clickable summary
 <dialog> → Modal dialog box
 <menu> → Command menu
 <menuitem> → Menu items

Example:
html
<details>
    <summary>Click to expand</summary>
    <p>This is hidden content that appears when you click the summary.</p>
    <p>More detailed information goes here.</p>
</details>

<dialog id="myDialog">
    <p>This is a dialog box!</p>
    <button onclick="document.getElementById('myDialog').close()">Close</button>
</dialog>

<button onclick="document.getElementById('myDialog').show()">Open Dialog</button>


 <details> → Expandable section
 <summary> → Clickable heading
 <dialog> → Popup dialog box

  24. Graphics & Vector Images

Canvas Drawing:
 <canvas> → JavaScript drawing area
 getContext() → Drawing methods

SVG Graphics:
 <svg> → Scalable Vector Graphics
 <circle> → Circle shape
 <rect> → Rectangle
 <line> → Line
 <path> → Complex shapes

Example:
html
<canvas id="myCanvas" width="200" height="100" style="border:1px solid black;">
</canvas>

<script>
    var canvas = document.getElementById('myCanvas');
    var ctx = canvas.getContext('2d');
    ctx.fillStyle = 'red';
    ctx.fillRect(10, 10, 100, 50);
</script>

<svg width="100" height="100">
    <circle cx="50" cy="50" r="40" stroke="black" strokewidth="2" fill="red" />
    <rect x="10" y="10" width="80" height="30" fill="blue" />
</svg>


 <canvas> → JavaScript drawing
 <svg> → Vector graphics
 <circle> → Circular shapes
 <rect> → Rectangular shapes

 25. Semantic HTML5 Layout

Semantic Layout Elements:
 <main> → Main content area
 <article> → Independent content
 <section> → Thematic grouping
 <aside> → Sidebar content
 <header> → Introductory content
 <footer> → Closing content
 <nav> → Navigation links
 <figure> → Media with caption
 <figcaption> → Figure caption

Example:
html
<header>
    <h1>Website Title</h1>
    <nav>
        <a href="#home">Home</a> |
        <a href="#about">About</a> |
        <a href="#contact">Contact</a>
    </nav>
</header>

<main>
    <article>
        <h2>Blog Post Title</h2>
        <p>Blog post content goes here...</p>
        <figure>
            <img src="image.jpg" alt="Description">
            <figcaption>Image caption</figcaption>
        </figure>
    </article>
    
    <aside>
        <h3>Related Links</h3>
        <ul>
            <li><a href="#link1">Related Article 1</a></li>
            <li><a href="#link2">Related Article 2</a></li>
        </ul>
    </aside>
</main>

<footer>
    <p>&copy; 2024 My Website. All rights reserved.</p>
    <address>Contact: email@example.com</address>
</footer>


 <main> → Primary content
<article> → Selfcontained content
<aside> → Supplementary content
<figure> → Media with caption

 26. HTML Entities & Special Characters

Common HTML Entities:
 &nbsp; → Nonbreaking space
 &lt; → Less than (<)
 &gt; → Greater than (>)
 &amp; → Ampersand (&)
 &quot; → Double quote (")
 &copy; → Copyright (©)
 &reg; → Registered (®)

Example:
html
<p>Use &lt; and &gt; for HTML tags: &lt;p&gt;paragraph&lt;/p&gt;</p>
<p>Copyright symbol: &copy; 2024</p>
<p>Registered trademark: Company&reg;</p>
<p>Ampersand: Smith &amp; Sons</p>
<p>Quotes: He said &quot;Hello World&quot;</p>
<p>Nonbreaking space: First&nbsp;Last</p>


 &lt; &gt; → HTML tag symbols
 &copy; → Copyright symbol
 &nbsp; → Nonbreaking space
 &amp; → Ampersand character

 27. Deprecated HTML Tags (Legacy)

Obsolete Tags (Do Not Use):
 <acronym> → Use <abbr> instead
 <applet> → Java applets (use JavaScript)
 <basefont> → Font styling (use CSS)
 <big> → Larger text (use CSS)
 <center> → Center alignment (use CSS)
 <font> → Font properties (use CSS)
 <frame> → Frames (use iframes)
 <frameset> → Frame sets (obsolete)
 <noframes> → Noframes content
 <strike> → Strikethrough (use <del>)
 <tt> → Teletype text (use <code>)

Example (for reference only):
html
<! DEPRECATED  DO NOT USE >
<font color="red" size="4">This is red text</font>
<center>This text is centered</center>
<strike>This text is strikethrough</strike>
<big>This text is bigger</big>

<! MODERN EQUIVALENTS >
<p style="color:red; fontsize:1.2em;">This is red text</p>
<p style="textalign:center;">This text is centered</p>
<del>This text is strikethrough</del>
<p style="fontsize:1.2em;">This text is bigger</p>


 <font> → Use CSS instead
 <center> → Use CSS textalign
 <strike> → Use <del> instead
 <big> → Use CSS fontsize

 28. Global HTML Attributes

Common Global Attributes:
 id → Unique identifier
 class → CSS class name
 style → Inline CSS
 title → Tooltip text
 lang → Language
 dir → Text direction
 data* → Custom data attributes
 hidden → Hides element
 contenteditable → Makes editable
 spellcheck → Spelling check

Example:
html
<p id="unique" class="highlight" title="Tooltip text">Styled paragraph</p>

<p lang="fr" dir="ltr">Ce texte est en français</p>

<div datauserid="12345" datarole="admin">User data</div>

<p hidden>This is hidden content</p>

<p contenteditable="true" spellcheck="true">You can edit this text</p>


 id → Unique identifier
 class → CSS styling
 data → Custom data
 contenteditable → Editable content

 29. HTML Validation & Best Practices

HTML Validation Rules:
 Proper nesting of elements
 Closing all required tags
 Using lowercase for tags
 Quoting all attribute values
 Including alt text for images
 Using semantic elements
 Proper document structure

Best Practices:
html
<! GOOD PRACTICE >
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF8">
    <title>Proper Document</title>
</head>
<body>
    <header>
        <h1>Main Heading</h1>
    </header>
    <main>
        <img src="image.jpg" alt="Descriptive text">
        <p>Wellstructured content</p>
    </main>
</body>
</html>

<! BAD PRACTICE >
<HTML>
<HEAD>
<TITLE>Bad Document</TITLE>
</HEAD>
<BODY>
<H1>Main Heading</H1>
<IMG SRC=image.jpg>
<P>Poorly structured content
</BODY>


 Proper DOCTYPE declaration
 Semantic element usage
 Alt text for accessibility
 Proper tag closing

30. HTML5 APIs & Features

HTML5 APIs:
 Geolocation API → Location data
 Web Storage → Local storage
 Canvas API → Graphics drawing
 Drag & Drop → Element dragging
 Web Workers → Background scripts
 ServerSent Events → Realtime updates

Example Usage:
html
<! Geolocation API >
<button onclick="getLocation()">Get Location</button>
<p id="location"></p>

<script>
function getLocation() {
    if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(showPosition);
    }
}
function showPosition(position) {
    document.getElementById("location").innerHTML = 
        "Latitude: " + position.coords.latitude + 
        "Longitude: " + position.coords.longitude;
}
</script>

<! Local Storage >
<script>
// Store data
localStorage.setItem("username", "JohnDoe");

// Retrieve data
var user = localStorage.getItem("username");
</script>


 Geolocation → User location
 Local Storage → Browser storage
 Canvas → Dynamic graphics
 Web Workers → Background processing

 31. Missing Tags from Your List

Additional Tags Not Covered Earlier:

Ruby Annotations (for East Asian typography):
html
<ruby>
  漢 <rp>(</rp><rt>kan</rt><rp>)</rp>
  字 <rp>(</rp><rt>ji</rt><rp>)</rp>
</ruby>

 <ruby> → Ruby annotations
 <rt> → Ruby text
 <rp> → Ruby parentheses

Bidirectional Text:
html
<p>Hello <bdi>إيان</bdi>  welcome!</p>
<p><bdo dir="rtl">This text is righttoleft</bdo></p>

<bdi> → Bidirectional isolation
<bdo> → Bidirectional override

Data Element:
html
<data value="12345">Product Code: ABC123</data>

<data> → Machinereadable value

Time Element:
html
<p>Event date: <time datetime="20241231">December 31, 2024</time></p>

<time> → Machinereadable date/time

Map & Area Elements:
html
<img src="planets.jpg" alt="Planets" usemap="#planetmap">
<map name="planetmap">
  <area shape="rect" coords="0,0,82,126" alt="Sun" href="sun.html">
  <area shape="circle" coords="90,58,3" alt="Mercury" href="mercury.html">
</map>

<map> → Image map definition
<area> → Clickable area in image map

Track Element:
html
<video controls>
  <source src="movie.mp4" type="video/mp4">
  <track src="subtitles_en.vtt" kind="subtitles" srclang="en" label="English">
</video>
<track> → Text tracks for media

MathML Element:
html
<math xmlns="http://www.w3.org/1998/Math/MathML">
  <mrow>
    <msup><mi>a</mi><mn>2</mn></msup>
    <mo>+</mo>
    <msup><mi>b</mi><mn>2</mn></msup>
    <mo>=</mo>
    <msup><mi>c</mi><mn>2</mn></msup>
  </mrow>
</math>
<math> → Mathematical notation

Meter Element:
html
<label>Disk usage: <meter value="0.6">60%</meter></label>
<meter> → Scalar measurement
 📚 Summary
This comprehensive HTML guide covers:
 Basic to advanced HTML elements
 Forms and input types
 Multimedia integration
 Semantic web structure
 Graphics and interactivity
 Best practices and validation
 HTML5 APIs and features
 All missing tags from your original list

Complete Tag Coverage:
 All basic structure tags
 All metadata tags  
 All sectioning tags
 All grouping content tags
 All textlevel semantics tags
 All edit tags
 All embedded content tags
 All table content tags
 All form tags
 All interactive elements
 All scripting tags
 All deprecated tags
 Ruby annotations (<ruby>, <rt>, <rp>)
 Bidirectional text (<bdi>, <bdo>)
 Data elements (<data>, <time>)
 Image maps (<map>, <area>)
 Media tracks (<track>)
 MathML (<math>)
 Measurement (<meter>)

Remember: HTML provides structure, CSS handles presentation, and JavaScript adds interactivity to create complete web applications.


