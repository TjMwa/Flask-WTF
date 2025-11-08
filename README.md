# Explanation for app.py which is Building a sample form using the above field types

## Created a Form Class: MyForm inherits from FlaskForm and includes various fields like StringField, PasswordField, BooleanField, etc., with appropriate validators

## Passed Form to Template: In the index function, an instance of MyForm is created and sent to index.html

## Handled Form Submission: The validate_on_submit method checks if the form is valid before processing data

## Retrieved and Displayed Data: If valid, form data is extracted and shown in the browser

## Secured Passwords: Used generate_password_hash to encrypt passwords for better security

## Explanation for app2.py which is an example of a simple Sign-up form using the Flask-WTF library where we use the field types mentioned above in our application

## {{ form.csrf_token }} adds a hidden input field to the form that contains a CSRF token. This is a security feature that helps prevent cross-site request forgery attacks

## {{ form.username.label }} renders an HTML label for the username field of the form

## {{ form.username }} renders an HTML input element for the username field of the form

## {{ form.password.label }} renders an HTML label for the password field of the form

## {{ form.password }} renders an HTML input element for the password field of the form

## {{ form. submit }} renders an HTML input element for the form's submit butto
