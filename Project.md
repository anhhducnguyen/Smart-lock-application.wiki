## Members

1. Nguyen Duc Anh

## Topic

## Introduce

### Why


### What

### How


### UML project

- Entity model diagram [Entity model](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22UW8uLToWk2TmGCTRfEwL%22%7D)
- UseCase diagram [UseCase](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22jEhu4R0sl7Ym2NLxA3Mh%22%7D)
- Activity diagram [Activity](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22CT_zwrTHj1BpMJcWZkTW%22%7D)
- Sequence diagram [Sequence](https://app.diagrams.net/#G1aycB_ICZ5spTGWvPHeyXakh26lZwChiH#%7B%22pageId%22%3A%22n1117ULwvE_Z6nBBALjo%22%7D)


### Database
#### NF1:
All domain values ​​of the columns present in the table (relation) contain only value elements (elements).
#### NF2:
+ IS NF1
+ Non-key attributes must have full functionality depending on the primary key
#### NF3:
+ It's NF2
+ Non-key attributes must directly depend on the primary key

### Analysis


### Web Developments
1. Django: An open-source PHP framework that facilitates rapid and efficient web application development, featuring an MVT architecture and useful utilities such as routing, Eloquent ORM, and Blade templating.

2. Aiven: A cloud service platform offering managed open-source databases and services (such as PostgreSQL, Kafka, Redis), simplifying deployment and management processes.

3. SSO (Single Sign-On): An authentication mechanism allowing users to log in once and access multiple applications without needing to log in again, enhancing security and user experience.

4. Bootstrap: An open-source CSS framework that enables quick and easy responsive web design with pre-built UI components like buttons, forms, and grid systems.

5. Postman: A popular API tool used for developing, testing, and managing APIs, allowing HTTP request sending, response inspection, and API collection creation for automated testing.

6. Heroku: A cloud platform as a service (PaaS) that enables developers to deploy, manage, and scale applications without managing infrastructure, supporting multiple programming languages like Node.js, Ruby, Python.

7. SMTP (Simple Mail Transfer Protocol): A standard protocol for sending emails over the Internet, widely used in applications to send emails from a server to recipients.

8. XAMPP: An open-source software package including Apache, MySQL, PHP, and Perl, used to set up a local web development environment on a computer, facilitating easy development and testing of web applications.

### Web Deployment

##### Step 1. Prepare the environment

 1. Create a Heroku account

 2. Register an account on [Heroku](https://www.heroku.com/).
Install Heroku CLI:

 3. Download and install Heroku Command Line Interface (CLI) from Heroku CLI.
Install Git:

If you don't have it yet, install Git from [Git](https://git-scm.com/).

##### Step 2. Prepare the encoding source
 1. Create web application:

Create a web application in the language and framework of your choice (e.g. Node.js, Python, Ruby, Java, etc.).

 2. Create Procfile:

Create a file named Procfile in the project root directory to define how your application should be run. Example for a Node.js application:

``` bash
web: vendor/bin/heroku-php-apache2 public/
```
##### Step 3. Log in to Heroku and create the app

 1. Login to Heroku from CLI:

``` bash
heroku login
```

 2. Create a new application:

``` bash
heroku create your-app-name ( traveleasy )
```

##### Step 4. Push the source code to Heroku

 1. Check if you already have a Git repository:

``` bash
git status
```

 2. Add all files to Git and commit:

``` bash
git add .
git commit -m "Initial commit"
```

 3. Push source code to Heroku:

``` bash
git push heroku main
```

##### Step 5. Configure environment variables


##### Step 6. Run the application

 1. Open the application on Heroku:

``` bash
heroku open
```
