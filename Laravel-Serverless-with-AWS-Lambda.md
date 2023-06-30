## Instalasi

### https://bref.sh/docs/installation/aws-keys.html
***


`npm install -g serverless`

`serverless config credentials --provider aws --key <key> --secret <secret>`

`composer require bref/bref`

### https://bref.sh/docs/frameworks/laravel.html
***

`composer require bref/bref bref/laravel-bridge --update-with-dependencies`

`php artisan vendor:publish --tag=serverless-config`

`serverless plugin install -n serverless-lift`




**error:** _serverless : File C:\Users\Ihsan\AppData\Roaming\npm\serverless.ps1 cannot be loaded because running scripts is disabled on this system_

**solution:** https://www.c-sharpcorner.com/article/how-to-fix-ps1-can-not-be-loaded-because-running-scripts-is-disabled-on-this-sys/


## Dokumentasi dan Referensi

https://bref.sh/docs/installation/aws-keys.html

https://www.serverless.com/framework/docs/providers/aws/guide/credentials/#creating-aws-access-keys

https://ap-southeast-2.console.aws.amazon.com/console/home?region=ap-southeast-2#

https://www.youtube.com/watch?v=rWExnXzUBqc