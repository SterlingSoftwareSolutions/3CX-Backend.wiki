## Sterling CRM Backend - Documentation
The Stirling CRM Backend is the REST API for a Customer Relationship Management system built using PHP & Laravel. It is tailor-made for the Stirling BPO call center. The frontend of this system can be found here: https://github.com/SterlingSoftwareSolutions/3CX-Frontend

## Installation (for development)
> You must have PHP, MySQL and Composer installed in your system<br>
XAMPP (Includes PHP & MySQL): https://www.apachefriends.org/<br>
Composer: https://getcomposer.org/
1. Clone the 3CX-Backend repository
```
git clone https://github.com/SterlingSoftwareSolutions/3CX-Backend.git
```
2. Navigate to the cloned repo
```
cd 3CX-Backend
```
3. Install dependencies
```
composer install
```
4. Copy `.env.example` into `.env` and update the values according to your setup (database credentials, etc.)
```
copy .env.example .env
```
5. Migrate the databases
```
php artisan migrate:fresh --seed
```
> `:fresh` will delete all existing content on the database, and `--seed` will populate the tables with mock data
6. Generate APP KEY
```
php artisan key:generate
```
7. Start the development server
```
php artisan serve
```
> This will serve the application on [http://localhost:8000](http://localhost:8000)

## API Documentation
The documentation for the REST API is built using Postman<br/>
Link: https://documenter.getpostman.com/view/25018275/2s8ZDR6Qau