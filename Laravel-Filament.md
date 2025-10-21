## Instalasi Laravel Filament:

`composer require filament/filament:"^3.2"`

`php artisan filament:install --panels`

`php artisan make:filament-user`

`php artisan migrate:fresh`

Halaman login: http://127.0.0.1:8000/admin/login

`php artisan make:model Poin -m`

`php artisan make:filament-resource Poin`

`php artisan optimize:clear`

`php artisan filament:clear-cached-components`

Filament akan membuat struktur di: app/Filament/Resources/PoinResource.php dan app/Filament/Resources/PoinResource/Pages/






## Untuk role spatie permission:

`composer require bezhansalleh/filament-shield`


## Untuk fitur login as:

`composer require lab404/laravel-impersonate`


## Install route API:

`php artisan install:api`


