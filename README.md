Automatic–Question–Paper–Generator (AQPG)

Web Application for Automatic Generation of Question Papers

About

AQPG is a web application that automates the creation of examination papers. Questions are classified according to the levels of Bloom’s Taxonomy and then selected randomly based on criteria such as difficulty level and marks distribution. 
GitHub
+1

Features:

Role-based modules (e.g., Admin, Faculty) for managing questions, faculties, etc.

Question bank stored in a database (MySQL) with metadata: Bloom’s level, difficulty, marks.

Randomised generation of full question papers with balanced distribution of difficulty/marks.

Web-based UI built using HTML5, CSS3, JavaScript, jQuery, AJAX. 
GitHub

Backend implemented in PHP, with MySQL database. 
GitHub

Technologies Used

PHP

MySQL

JavaScript, jQuery

Bootstrap (CSS framework)

HTML5, CSS3, AJAX

MySQL database for question bank and paper generation logic 
GitHub

Getting Started
Prerequisites

A web-server environment (Apache/Nginx) supporting PHP

MySQL database

Browser with JavaScript enabled

Ability to configure database connection credentials

Installation

Clone or download the repository.

Copy all files to your web server directory (e.g. /var/www/html/aqpg).

Create a MySQL database (e.g., aqpg_db) and import the provided schema (check /db directory).

Open the configuration file in db/ or root (e.g., config.php) and set your DB hostname, username, password, database name.

Ensure the admin/, faculty/ folders are accessible and the web-server user has read/write permission if required.

Navigate in your browser to http://<your server>/index.php and login as Admin (default credentials if provided).

Add Faculties, Questions, set the marks/difficulty/levels, and generate question papers.

Usage Guide

Admin login: Add/modify/delete faculties, questions, modules, courses.

Faculty login: Select subject/course, define paper parameters e.g. total marks, difficulty distribution, number of questions.

Generate Paper: Click “Generate Paper” to randomly create a question paper meeting the specified criteria. The output can be viewed and/or downloaded.

Question metadata: Each question should be tagged with a Bloom’s taxonomy level (e.g. Remember, Understand, Apply, Analyse, Evaluate, Create), difficulty rating, and mark value.

Randomisation logic: Ensures variation across papers, prevents repetition and ensures coverage across difficulty levels.

Directory Structure
/admin/           – Admin module files  
/css/             – Stylesheets (Bootstrap, custom)  
/db/              – Database scripts, config files  
/faculty/         – Faculty module files  
/fonts/           – Font assets  
/images/          – Image assets (logos, icons)  
index.php         – Entry-point (login/dashboard)  
Read me.txt       – Original project description  

Customisation

Modify the Bootstrap theme or CSS in /css/ to change look & feel.

Adjust the question selection algorithm in the PHP backend if you want to tweak difficulty counts, marks distribution or question pool selection strategy.

Extend the question bank schema to include additional metadata (e.g. module outcomes, tags).

Add export functionality (PDF / DOCX) for the generated papers (future enhancement).

Contributing

If you would like to contribute:

Fork the repository.

Create a new feature-branch.

Submit pull requests with a clear description of changes.

Adhere to coding standards (indentation in PHP, comments for logic changes).

Ensure database schema changes are documented and migration scripts provided.
