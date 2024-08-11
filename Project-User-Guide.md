# Project User Guide
## Prerequisite
Docker installed on your system: https://www.docker.com/
## Step by Step Instructions
### 1. Clone the repository
`git clone https://github.com/ptduy14/laravel-api-v2.git`
### 2. Set up the `.env` file
Make sure the database key in the `.env` file matches the key of the database container.
### 3. Run the containers
Use the command below to start the containers: `docker-compose up -d`
### 4. Check running containers
Use this command to verify that the containers are running: `docker ps`
### 5. Access the app container and set up the application
SSH into the app container: `docker exec -it <container_id> sh`

Run the following commands inside the container:
* Install dependencies: `composer install`
* Generate the application key: `php artisan key:generate`
* Run the database migrations: `php artisan migrate`
* Seed the database: `php artisan db:seed --class=SeederName`
> Note: Make sure to run these commands and the seeders in the correct order to ensure the sample data is inserted correctly.

### Access the web server
Open your browser and go to http://localhost:8000/api/documentation to test the API.

