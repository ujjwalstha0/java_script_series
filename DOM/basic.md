HTML : create structure 
css: cascading style sheets for beautifyng it 
javascript: make it interactive

Dom : it is document object model
    it can change:
     ~ html text
     ~chagne text color
     ~change background color
     ~display current date
     ~read text from html
     ~ change multiple html element
     


     Okay, first, don't panic. You have an exam today, and you say you know almost nothing about JavaScript. We need to prepare strategically.

I've gone through all 9 topics you provided. Your teacher is mainly testing one concept:

# DOM (Document Object Model)

Your exam will probably give you some HTML elements and ask you to manipulate them using JavaScript.

The good news is that **almost all 9 questions follow the same pattern.**

I'll teach you from zero, focusing on:
1. Understanding HTML tags, IDs and classes.
2. Understanding JavaScript DOM selectors.
3. Learning the code patterns.
4. Preparing for the practical exam.
5. Practising questions similar to your teacher's.

# PART 1: First understand HTML

Before JavaScript, you must understand these three things.

### 1. What is a tag?

Look at this:

```html
<p>Hello Students</p>
```

Here:
- `<p>` = Opening tag.
- `Hello Students` = Content.
- `</p>` = Closing tag.

Another example:

```html
<h1>Welcome</h1>
<button>Click Me</button>
```

Common HTML tags:

| Tag | Meaning |
|---|---|
| `<p>` | Paragraph |
| `<h1>` | Heading |
| `<h2>` | Smaller heading |
| `<button>` | Button |
| `<div>` | Container |
| `<input>` | Input field |
| `<img>` | Image |

### 2. What is an ID?

An ID gives an HTML element a unique identity.

Example:

```html
<p id="demo">Hello</p>
```

Here, `demo` is the ID.

We use an ID to find a particular HTML element.

### 3. What is a Class?

A class groups multiple HTML elements together.

Example:

```html
<p class="student">Ram</p>

<p class="student">Hari</p>

<p class="student">Sita</p>
```

All three paragraphs have the same class: `student`.

### Remember this table!

| Tag | ID | Class |
|---|---|---|
| `<p>` | `id="demo"` | `class="student"` |
| Identifies element type | Identifies one element | Groups elements |
| Multiple elements can have the same tag | Should be unique | Can be shared |

This is important because your exam specifically mentions tag, ID and class selectors.

---

# PART 2: The most important JavaScript concept

## What is DOM?

DOM stands for Document Object Model.

In simple language:

**DOM allows JavaScript to access and change HTML elements.**

For example:

HTML:

```html
<p id="demo">Hello</p>
```

JavaScript:

```javascript
document.getElementById("demo").innerHTML = "Welcome";
```

The browser changes Hello into Welcome.

That's DOM!

## Understand these 5 important words

| Word | Simple meaning |
|---|---|
| `document` | Your webpage |
| `getElementById()` | Find an element by ID |
| `getElementsByTagName()` | Find elements by tag |
| `getElementsByClassName()` | Find elements by class |
| `innerHTML` | Change or read content |

These are the foundation of your exam.

---

# PART 3: Learn the 9 questions

Let's go through your teacher's questions one by one.

## Q1. Change Text

**Question:** Change the paragraph text when a button is clicked.

```html
<p id="demo">Hello</p>

<button onclick="changeText()">Click</button>

<script>

function changeText() {

    let para = document.getElementById("demo");

    para.innerHTML = "New Text Changed";

}

</script>
```

### Understand the code

**Line 1:**

```html
<p id="demo">Hello</p>
```

Creates a paragraph with ID demo.

**Line 2:**

```html
<button onclick="changeText()">Click</button>
```

Creates a button. When clicked, it calls the function `changeText()`.

**Line 3:**

```javascript
function changeText() {
```

Creates a function.

**Line 4:**

```javascript
let para = document.getElementById("demo");
```

Finds the paragraph having ID demo and stores it in a variable called para.

**Line 5:**

```javascript
para.innerHTML = "New Text Changed";
```

Changes the paragraph's text.

### Exam trick

Whenever the question says:
- Change text.
- Update text.
- Replace content.

Remember:

```javascript
element.innerHTML = "New Text";
```

---

## Q2. Change Color

**Question:** Change paragraph text color to red.

```html
<p id="demo">Hello</p>

<button onclick="changeText()">Click</button>

<script>

function changeText() {

    let para = document.getElementById("demo");

    para.style.color = "red";

}

</script>
```

Only one important new thing:

```javascript
para.style.color = "red";
```

Meaning: Change the text color to red.

Remember:

| Requirement | JavaScript |
|---|---|
| Text color | `style.color` |
| Background color | `style.backgroundColor` |
| Font size | `style.fontSize` |

For example:

```javascript
para.style.backgroundColor = "yellow";

para.style.fontSize = "30px";
```

---

## Q3. Show Date

**Question:** Display the current date and time when the button is clicked.

```html
<p id="demo">Hello</p>

<button onclick="changeText()">Show Date</button>

<script>

function changeText() {

    document.getElementById("demo").innerHTML = Date();

}

</script>
```

New concept:

```javascript
Date()
```

It returns the current date and time.

This line:

```javascript
document.getElementById("demo").innerHTML = Date();
```

Finds the paragraph and replaces Hello with the current date and time.

**Remember: `Date()` is a built-in JavaScript function.**

---

## Q4. Read Text from HTML

**Question:** Read the paragraph text and display it in the console.

```html
<p id="msg">Welcome Students</p>

<button onclick="readText()">Read Text</button>

<script>

function readText() {

    console.log(document.getElementById("msg").innerHTML);

}

</script>
```

Here is something important.

There is a difference between changing and reading text.

**Changing:**

```javascript
element.innerHTML = "Hello";
```

**Reading:**

```javascript
console.log(element.innerHTML);
```

`console.log()` displays the result in the browser console.

To open the console:
1. Open your webpage in Chrome.
2. Press F12.
3. Select Console.

---

# PART 4: Tag, ID and Class selectors

THIS IS THE MOST IMPORTANT SECTION FOR YOUR EXAM.

Your teacher has given three different ways to select HTML elements.

## Q5. Change Multiple Elements (Tag Selector)

First, understand the tag selector.

HTML:

```html
<p>Paragraph 1</p>
<p>Paragraph 2</p>
<p>Paragraph 3</p>
<p>Paragraph 4</p>
<p>Paragraph 5</p>
<p>Paragraph 6</p>
```

Here we have six paragraph tags.

We can select all paragraphs using:

```javascript
document.getElementsByTagName("p");
```

Why `"p"`?

Because we want to select paragraph tags.

### Understand the complete code

```html
<p>Paragraph 1</p>
<p>Paragraph 2</p>
<p>Paragraph 3</p>
<p>Paragraph 4</p>
<p>Paragraph 5</p>
<p>Paragraph 6</p>

<button onclick="changeAll()">Change All</button>

<script>

function changeAll() {

    let items = document.getElementsByTagName("p");

    for (let i = 0; i < items.length; i++) {

        items[i].style.color = "red";

    }

}

</script>
```

### What is a loop?

A loop repeats code.

For example:

```javascript
for (let i = 0; i < 6; i++) {

    console.log(i);

}
```

Output:

```text
0
1
2
3
4
5
```

Understand these three parts:

```javascript
for (let i = 0; i < items.length; i++)
```

| Code | Meaning |
|---|---|
| `let i = 0` | Start from 0 |
| `i < items.length` | Continue until all elements are processed |
| `i++` | Increase by 1 |

Why do we use `items[i]`?

Because it selects each paragraph one by one.

For example:

```javascript
items[0]
```

First paragraph.

```javascript
items[1]
```

Second paragraph.

```javascript
items[2]
```

Third paragraph.

And so on.

**Exam trick:** If the question says change ALL paragraph colors, use a for loop.

---

## Q6. Class Selector Practice

HTML:

```html
<p class="note">Note 1</p>
<p class="note">Note 2</p>
<p class="note">Note 3</p>
<p class="note">Note 4</p>
<p class="note">Note 5</p>
```

Here, all paragraphs have the class `note`.

To select them:

```javascript
document.getElementsByClassName("note");
```

Complete answer:

```html
<p class="note">Note 1</p>
<p class="note">Note 2</p>
<p class="note">Note 3</p>
<p class="note">Note 4</p>
<p class="note">Note 5</p>

<button onclick="highlight()">Highlight</button>

<script>

function highlight() {

    let notes = document.getElementsByClassName("note");

    for (let i = 0; i < notes.length; i++) {

        notes[i].style.fontSize = "30px";

    }

}

</script>
```

What does this do?

1. Selects all elements having class note.
2. Runs a loop.
3. Changes the font size of every element to 30px.

Notice something?

Compare Q5 and Q6:

Q5:

```javascript
let items = document.getElementsByTagName("p");
```

Q6:

```javascript
let notes = document.getElementsByClassName("note");
```

The only major difference is how we select elements.

---

# PART 5: querySelector – Very important

Now we reach Q7.

There are two important methods:

1. `querySelector()`
2. `querySelectorAll()`

First, understand the difference.

## A. querySelector()

HTML:

```html
<p class="item">Original Text 1</p>
<p class="item">Original Text 2</p>
<p class="item">Original Text 3</p>
```

JavaScript:

```javascript
document.querySelector('.item').innerHTML = "Updated Text";
```

What happens?

Only the FIRST element with class item changes.

Result:

```text
Updated Text
Original Text 2
Original Text 3
```

Why?

Because `querySelector()` selects only the first matching element.

### Important: Why is there a dot before item?

```javascript
document.querySelector('.item');
```

Because `.item` means class selector.

Remember these three symbols:

| Selector | Meaning | Example |
|---|---|---|
| `p` | Tag | `querySelector("p")` |
| `#` | ID | `querySelector("#demo")` |
| `.` | Class | `querySelector(".item")` |

This is extremely important.

## B. querySelectorAll()

Suppose you want to change all three paragraphs.

Use:

```javascript
document.querySelectorAll('.item');
```

Complete code:

```html
<p class="item">Original Text 1</p>
<p class="item">Original Text 2</p>
<p class="item">Original Text 3</p>

<p>Leave me alone</p>

<button onclick="changeBtn()">Change All Text</button>

<script>

function changeBtn() {

    const allItems = document.querySelectorAll('.item');

    allItems.forEach((element, index) => {

        element.textContent = `Updated Text ${index + 1}`;

    });

}

</script>
```

### Understand this new concept:

```javascript
const allItems = document.querySelectorAll('.item');
```

Selects all elements with class item.

What is `const`?

It creates a variable whose value cannot be reassigned.

For now, just remember that `let` and `const` both create variables, but they have different reassignment rules.

### What is forEach?

`forEach()` is another way to repeat code for each element in a collection.

Example:

```javascript
allItems.forEach((element, index) => {

    element.textContent = "Updated Text";

});
```

Meaning:
- `element` represents the current HTML element.
- `index` represents its position, starting from 0.
- The code runs for each selected element.

### What is textContent?

It reads or changes the text inside an HTML element.

Example:

```javascript
element.textContent = "Hello";
```

Changes the text to Hello.

For your exam, remember:

| Method | What it selects |
|---|---|
| `querySelector()` | First matching element |
| `querySelectorAll()` | All matching elements |

---

## C. querySelector with tag

Your teacher also gave:

```javascript
document.querySelector('p').innerHTML = "Updated Text";
```

This selects the first paragraph on the webpage.

Why?

Because `p` is the HTML tag selector.

## D. querySelector with ID

Your teacher gave:

```javascript
document.querySelector('#item').innerHTML = "Updated Text";
```

This selects the element with ID item.

Why `#`?

Because `#` represents an ID selector.

---

# PART 6: Show / Hide Element

## Q8. Hide Element

HTML:

```html
<p id="text">This is visible</p>

<button onclick="hideText()">Hide</button>
```

JavaScript:

```javascript
function hideText() {

    document.getElementById("text").style.display = "none";

}
```

New concept:

```javascript
style.display = "none";
```

It hides the HTML element.

Think of it this way:

- `block` = Display the element.
- `none` = Hide the element.

Complete code:

```html
<p id="text">This is visible</p>

<button onclick="hideText()">Hide</button>

<script>

function hideText() {

    document.getElementById("text").style.display = "none";

}

</script>
```

---

# PART 7: Toggle Visibility

## Q9. Toggle Element

This is a little more difficult, but I'll make it simple.

What does toggle mean?

**Toggle means switching between two states.**

For example:
- Visible → Hidden.
- Hidden → Visible.

Your teacher's code:

```html
<p id="box">Toggle Me</p>

<button onclick="toggleBox()">Toggle</button>

<script>

function toggleBox() {

    let box = document.getElementById("box");

    if (box.style.display === "none") {

        box.style.display = "block";

    } else {

        box.style.display = "none";

    }

}

</script>
```

### Understand the IF condition

```javascript
if (box.style.display === "none")
```

It checks whether the element is hidden.

If it is hidden:

```javascript
box.style.display = "block";
```

Show the element.

Otherwise:

```javascript
box.style.display = "none";
```

Hide the element.

### Understand this table

| Current condition | Button clicked | Result |
|---|---|---|
| Visible | First click | Hidden |
| Hidden | Second click | Visible |
| Visible | Third click | Hidden |
| Hidden | Fourth click | Visible |

This is called toggle functionality.

---

# PART 8: MOST IMPORTANT EXAM REVISION TABLE

If you remember this table, you will understand the majority of your practical questions.

| Question | Selector / Code |
|---|---|
| Find by ID | `getElementById("demo")` |
| Find by tag | `getElementsByTagName("p")` |
| Find by class | `getElementsByClassName("note")` |
| Find first matching element | `querySelector(".item")` |
| Find all matching elements | `querySelectorAll(".item")` |
| Change text | `innerHTML = "Hello"` |
| Read text | `console.log(element.innerHTML)` |
| Change text color | `style.color = "red"` |
| Change background | `style.backgroundColor = "yellow"` |
| Change font size | `style.fontSize = "30px"` |
| Hide element | `style.display = "none"` |
| Show element | `style.display = "block"` |
| Get date | `Date()` |

## Learn these symbols

| Symbol | Meaning |
|---|---|
| `.` | Class selector in CSS/querySelector |
| `#` | ID selector in CSS/querySelector |
| `()` | Function call or method arguments |
| `{}` | Code block |
| `[]` | Access an element by index |
| `===` | Strict equality comparison |
| `++` | Increase by one |
| `=` | Assignment |

---

# PART 9: How to prepare for your practical exam

I want you to memorize these five code patterns.

**Pattern 1: Select an element by ID**

```javascript
let element = document.getElementById("demo");
```

**Pattern 2: Select multiple elements by tag**

```javascript
let items = document.getElementsByTagName("p");
```

**Pattern 3: Select multiple elements by class**

```javascript
let items = document.getElementsByClassName("note");
```

**Pattern 4: Select using querySelector**

```javascript
document.querySelector(".item");
```

**Pattern 5: Loop through all elements**

```javascript
for (let i = 0; i < items.length; i++) {

    items[i].style.color = "red";

}
```

These are your building blocks.

If your teacher changes the question slightly, you can still solve it.

---

# PART 10: Your mock exam

Now let's test whether you understood anything.

I'll give you five questions similar to your teacher's practical exam.

Try answering without looking at the previous explanations.

**Question 1: ID Selector**

Given:

```html
<p id="demo">Hello World</p>

<button onclick="change()">Change</button>
```

Write JavaScript to change Hello World into Welcome Students.

**Question 2: Class Selector**

Given:

```html
<p class="student">Ram</p>
<p class="student">Hari</p>
<p class="student">Sita</p>
```

Write JavaScript to change the text color of all three paragraphs to blue using a for loop.

**Question 3: Tag Selector**

Given:

```html
<h1>Heading 1</h1>
<h1>Heading 2</h1>
<h1>Heading 3</h1>
```

Write JavaScript to change the background color of all headings to yellow.

**Question 4: querySelector**

Given:

```html
<p class="note">First</p>
<p class="note">Second</p>
<p class="note">Third</p>
```

Which method will change only the first paragraph?

A. `querySelector()`

B. `querySelectorAll()`

C. `getElementsByClassName()`

**Question 5: Toggle**

Explain what happens when we execute:

```javascript
box.style.display = "none";
```

And what happens when we execute:

```javascript
box.style.display = "block";
```

---

### My final advice for today's exam

Don't waste time trying to memorize all nine programs word for word.

Understand these four things:

1. **Selection:** How to find an HTML element.
2. **Modification:** How to change its text, color or size.
3. **Loop:** How to change multiple elements.
4. **Condition:** How to show/hide elements using if-else.

Once you understand these, you can solve variations of almost every question in your syllabus.

**Start by answering Question 1. I'll check your answer like an examiner and correct you before moving to Question 2.**