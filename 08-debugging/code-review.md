# Code Review Exercise

## Issue 1: Heading Structure

The index.html page uses multiple h1 tags throughout the page, which is against the html best practices of only using 1 h1 on any page. This means the main title of the page as well as every section header are treated as equal in the page hierarchy, when they clearly are not equal visually. To fix this issue, we should change every h1 on the page except for the first one to an h2, change every h2 to an h3, and change every h3 to an h4 to fix the heading hierarchy. If the headings should retain the same visual appearance, this will also require some css changes.

![Screenshot of webpage with two consecutive h1 heading labels shown](../images/10-debugging/heading-bug.png)

Initial code (snippet):

```html
<h1 class="heading-1">Scottish Fold</h1>
...
<h1>Introduction</h1>
...
<h1 class="clear-margin-bottom">History</h1>
...
<h2 class="clear-margin-top">Origin</h2>
...
<h3>Origin</h3>
```

Updated code:

```html
<h1 class="heading-1">Scottish Fold</h1>
...
<h2>Introduction</h2>
...
<h2 class="clear-margin-bottom">History</h2>
...
<h3 class="clear-margin-top">Origin</h3>
...
<h4>Origin</h4>
```

## Issue 2: Form Labels not Associated with Inputs

The Name, Username, Email, and Phone Number inputs in the feedback form at the end of the page do not have proper labels associated with them. While there are span elements present to visually label each field, these are not properly associated with the input elements as a label tag would be. Associating labels with inputs makes the form easier to navigate with a screen reader and allows each field to be edited by clicking on the associated label.

Initial code:

```html
<p class="label-input-group form-element-container">
  <span class="form-label">Name</span>
  <input
    aria-label="name"
    class="form-input-box"
    type="text"
    id="name"
    name="name"
  />
</p>
```

Updated code:

```html
<p class="label-input-group form-element-container">
  <label for="name" class="form-label">Name</label>
  <input
    aria-label="name"
    class="form-input-box"
    type="text"
    id="name"
    name="name"
  />
</p>
```

These changes should also be applied to the three other form inputs with the same problem: Username, Email, and Phone Number.
