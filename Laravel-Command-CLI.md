php artisan make:controller namacontroller -r

php artisan make:migration create_students_table

php artisan make:model Student

php artisan migrate

php artisan migrate:fresh

php artisan migrate:rollback

php artisan cache:clear

php artisan route:cache

php artisan db:seed --class=CreateAdminUserSeeder

php artisan db:seed --class=PermissionTableSeeder

`echo "" > storage/logs/laravel.log` (untuk membersihkan log laravel)

`php artisan make:model Picture -mcr` (untuk membuat migrasi, model, dan controller)