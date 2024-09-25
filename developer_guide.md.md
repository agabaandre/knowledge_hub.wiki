
# Developer Guide for Africa CDC Knowledge Hub

This guide covers the setup, maintenance, and extension of the Africa CDC Knowledge Hub platform.

---

## 1. System Requirements

Ensure your development environment meets the following requirements:

- PHP: 8.x or later
- Node.js: 16.x or later
- Composer: For PHP dependency management
- MySQL/MariaDB: Database system
- Redis (Optional but recommended): For caching

---

## 2. Setting Up the Development Environment

### Step 1: Clone the Repository

Clone the Africa CDC Knowledge Hub repository from GitHub:

```bash
git clone https://github.com/Africa-cdc-Khub/knowledge_hub.git
```

Move into the project directory:

```bash
cd knowledge_hub
```

### Step 2: Set Up Environment Configuration

Create the `.env` file from the example file:

```bash
cp .env.example .env
```

Update the `.env` file with your local database credentials and environment settings:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=khub
DB_USERNAME=root
DB_PASSWORD=
```

Other important configurations:

```env
APP_URL=http://localhost
STATES_ENABLED=TRUE
ADMIN_UNITS_ENABLED=FALSE
```

---

## 3. Install Dependencies

### PHP Dependencies

Install PHP dependencies using Composer:

```bash
composer install --ignore-platform-reqs
```

### JavaScript Dependencies

Install JavaScript dependencies using npm:

```bash
npm install
```

---

## 4. Database Setup

### Step 1: Create a Local Database

Create a new local database using **phpMyAdmin** or MySQL, e.g., `khub`.

### Step 2: Run Database Migrations

Run migrations to set up the database schema:

```bash
php artisan migrate
```

### Step 3: Seed the Database

Seed the database with initial data:

```bash
php artisan db:seed
```

### Step 4: Set Storage Links

Create symbolic links for file storage:

```bash
php artisan storage:link
```

---

## 5. Running the Application

### Step 1: Start Local Development Server

To run the application locally, use the following command:

```bash
php artisan serve
```

By default, the application will run on `http://localhost:8000`.

### Step 2: Frontend Development

For local frontend development, run:

```bash
npm run dev
```

This command watches for changes and automatically rebuilds frontend assets.

---

## 6. Additional Development Tasks

### Running Tests

To run tests, ensure you have the testing environment configured in your `.env` file:

```env
DB_CONNECTION=sqlite
DB_DATABASE=:memory:
```

Then, run the tests:

```bash
php artisan test
```

### Queues and Workers

If your application uses queues for background tasks, start the queue worker by running:

```bash
php artisan queue:work
```

### Database Migrations

If you add new database changes, apply migrations using:

```bash
php artisan migrate
```

---

## 7. Deploying the Application

When deploying the application, follow these steps:

1. **Set up the production environment**: Ensure the production server has Apache/Nginx, PHP, MySQL, and Node.js installed.

2. **Clone the repository** from GitHub to the production server:

   ```bash
   git clone https://github.com/Africa-cdc-Khub/knowledge_hub.git
   ```

3. **Install PHP and JavaScript dependencies**:

   - PHP dependencies:
     ```bash
     composer install --no-dev
     ```

   - JavaScript dependencies:
     ```bash
     npm install
     npm run build
     ```

4. **Configure the environment**: Update the `.env` file with production-specific settings (database, caching, URL).

5. **Run database migrations and seeders**:

   - Migrate the database:
     ```bash
     php artisan migrate --force
     ```

   - Seed the database:
     ```bash
     php artisan db:seed --force
     ```

6. **Set folder permissions** (Linux): Ensure the storage and public directories have the correct permissions:

   ```bash
   sudo chown -R www-data:www-data /var/www/html/knowledge_hub
   sudo chmod -R 775 /var/www/html/knowledge_hub
   sudo chmod -R 777 storage public
   ```

7. **Start the application** by configuring the web server (Apache/Nginx) and setting up queue workers for background tasks:

   ```bash
   php artisan queue:work --daemon
   ```

---
