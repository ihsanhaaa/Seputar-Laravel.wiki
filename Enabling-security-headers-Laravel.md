`php artisan make:middleware SecureHeaders`

go to /app/http/middleware

get this file [https://drive.google.com/file/d/1kE-N2KO-gilvJ_S9UZEehP8C06NtXWli/view?usp=sharing](https://drive.google.com/file/d/1kE-N2KO-gilvJ_S9UZEehP8C06NtXWli/view?usp=sharing) and save to /app/http/middleware

and updating /app/http/kernel.php file, add this `\App\Http\Middleware\SecureHeaders::class`


***


source: 

https://danieldusek.com/enabling-security-headers-for-your-website-with-php-and-laravel.html

https://dcblog.dev/laravel-security-headers