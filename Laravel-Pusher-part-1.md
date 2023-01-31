go to `https://dashboard.pusher.com/apps/1546176/getting_started`

`composer require pusher/pusher-php-server`

copy to env

`PUSHER_APP_ID=1546176`

`PUSHER_APP_KEY=9a66e08c920776a2d056`

`PUSHER_APP_SECRET=56bd61d0b605728db420`

go to `config/broadcasting.php`

edit option

'options' => [

  'cluster' => 'ap1',

  'useTLS' => true

],

`php artisan make:event NewNotification`




sumber: https://youtube.com/playlist?list=PLSrCeSrrFkMXBl7yOHPD5zjB_rIm6dIJE