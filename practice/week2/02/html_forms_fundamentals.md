
# Week 2 – Day 2: HTML Forms and Input Elements

## 1. Introduction

HTML forms provide a mechanism for collecting information
from users through a web browser.

Forms are commonly used in:

- Student registration systems
- Login and authentication systems
- Search engines
- Online applications
- Profile management systems
- Feedback systems

In the Student Profile Management System, forms will be
used to register students, authenticate users and update
student information.

## 2. The HTML Form Element

The <form> element defines a container for interactive
controls used to collect user information.

Example:

```html
<form action="process.php" method="post">
    <input type="text" name="fullname">
    <button type="submit">Submit</button>
</form>
```

### Form Attributes

- action: Specifies where the submitted data should be sent.
- method: Specifies the HTTP method used to submit data.
- enctype: Specifies how form data should be encoded.
- autocomplete: Controls automatic completion of form fields.

## 3. HTTP Form Methods

### GET Method

The GET method normally appends submitted form data
to the URL as query parameters.

It is suitable for:

- Search operations
- Filtering information
- Retrieving non-sensitive information

GET should not be used to submit passwords or other
confidential information.

### POST Method

The POST method sends form data in the HTTP request body.

It is commonly used for:

- User registration
- User authentication
- Updating records
- Uploading files

POST does not automatically encrypt submitted information.
HTTPS is required to protect data during transmission.

## 4. Common HTML Input Types

| Input Type | Purpose |
|------------|---------|
| text | Collects ordinary text |
| email | Collects email addresses |
| password | Masks password characters |
| number | Collects numeric values |
| tel | Collects telephone numbers |
| date | Collects dates |
| radio | Selects one option from a group |
| checkbox | Selects independent options |
| file | Selects files for upload |
| hidden | Includes non-visible form data |
| submit | Submits a form |
| reset | Resets controls to initial values |

## 5. Common Input Attributes

- id: Uniquely identifies an HTML element.
- name: Identifies a field during form submission.
- value: Specifies the value of a control.
- placeholder: Provides a short input hint.
- required: Makes a field compulsory.
- minlength: Specifies minimum text length.
- maxlength: Specifies maximum text length.
- readonly: Prevents editing of supported controls.
- disabled: Disables a control.
- pattern: Defines an expected input pattern.
- autocomplete: Provides browser autofill guidance.

The name attribute is particularly important because
submitted form data is generally represented as
name-value pairs.

## 6. Labels and Accessibility

The <label> element describes a form control.

Example:

```html
<label for="fullname">Full Name:</label>
<input type="text" id="fullname" name="fullname">
```

The for attribute of the label must match the id
attribute of the associated input element.

Proper labels improve accessibility and usability.

A placeholder should not replace a label.

## 7. Additional Form Elements

### Select Element

The <select> element creates a dropdown list.

```html
<select name="level">
    <option value="100">100 Level</option>
    <option value="200">200 Level</option>
</select>
```

### Textarea Element

The <textarea> element collects multiline text.

```html
<textarea name="address" rows="4"></textarea>
```

### Fieldset and Legend

The <fieldset> element groups related form controls.

The <legend> element provides a description of the group.

### Button Element

The <button> element creates an interactive button.

Common button types include:

- submit
- reset
- button

## 8. HTML Form Validation

HTML5 provides built-in browser validation through
attributes such as:

- required
- minlength
- maxlength
- pattern
- min
- max

Input types such as email also provide basic validation.

Client-side validation improves usability but cannot
replace server-side validation.

Users can bypass browser validation, so PHP must
independently validate submitted information when
backend development begins.

## 9. File Uploads

The file input allows users to select local files.

```html
<input type="file" name="profile_image"
       accept="image/*">
```

Forms that upload files normally require:

- method="post"
- enctype="multipart/form-data"

The accept attribute provides a file selection hint.
It does not guarantee that a selected file is safe.

Server-side file validation is necessary.

## 10. Form Submission Process

1. The browser displays the HTML form.
2. The user enters information.
3. The user clicks the submit button.
4. The browser performs applicable HTML validation.
5. The browser constructs an HTTP request.
6. The request is sent to the form's destination.
7. The server processes the submitted information.
8. The server returns a response.

## 11. Practical Exercises

Create the following HTML pages:

1. registration.html
2. login.html
3. edit-profile.html

Each page should contain:

- A valid HTML5 document structure
- Semantic HTML elements
- Appropriate form controls
- Accessible labels
- Suitable validation attributes
- Descriptive HTML comments

## 12. Current Development Scope

These pages are static frontend prototypes.

They do not currently provide:

- Database connectivity
- Actual student registration
- Authentication
- Password verification
- Persistent profile updates
- Server-side file uploads

These functionalities will be implemented during
JavaScript, PHP and database development.

## 13. Expected Learning Outcomes

After completing this practical, students should
understand how HTML forms collect information and
prepare it for server-side processing.
