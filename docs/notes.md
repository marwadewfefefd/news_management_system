# Biggest Docker and php Challenge & Solution
## problem 1 : php page redirection
page redirection "header('Location: ...')" in PHP failed because of HTML output which are  (whitespaces and html) since there was whitespaces at the begining of the page before the start of the <?php tag
and HTML which was inside the echo  were both sent before calling session_start() and header() .

**Solution:**
Moved session_start() and redirection logic to the very top of PHP pages before any HTML output.

---

## problem2: php and mysql connection error
PHP could not connect to MySQL using localhost inside a Docker container so the tables data was not fetched in the tables in the website.

**Solution:** 
Updated the database database host connection from `localhost` to `db` (the Docker Compose service name).
**note:**attached screen shots of the problem in docs/screenshots/error_occured

# Most Important Git & GitHub Lesson
1. **Feature Branches & Pull Requests:** learned how to work on separated branches and open Pull Requests on GitHub to review and merge the brances cleanly into main especially how it was used on the assignment for the documentaion

2. **commits:** using structured commit prefixes (feat:,fix:)
---
## i learned that there is two types of volumes,**named volumes** and **bind mount** 
- named volumes :  db_data in db_data:/var/lib/mysql
- bind mount: ./db/news.sql:/docker-entrypoint-initdb.d/news.sql this is the initalization file that is used to create the database for the first time,but then the new news posts are not stored here they are stored in db_data volume
---
# chalenges i faced during deploying to VPS
## 1. premission problem when adding or editing news posts
after deploying my project on the Vps whenever i needed to add a new news post or edit one there was a problem with the images of the posts and it was related with not having the premission to write to the uploads folder.
**solution:**
to solve this problem i updated the start up command in my docker-compose.yml file by adding the command 
```bash
command: >
      sh -c "mkdir -p /var/www/html/uploads &&
            chown -R www-data:www-data /var/www/html/uploads &&
            chmod -R u+rwX,go+rX /var/www/html/uploads &&
            apache2-foreground"
```
i used `chown` to change the folder ownership to www-data which is the user used by apache and used `chmod` to give it the required permissions .
## 2. docker permission problem 
when i first tried to run the project on the vps using 
```bash
docker compose up -d --build
```
i got a permission denied error,i discovered thatmy current linux user di not have permission to communicate with the docker daemon.
**solution:**
to solve this i added `sudo` before docker commands.
```bash
sudo docker compose up -d --build
```
