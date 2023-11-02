- [Protokoll Entstehung](Entstehung)
- [Modul Transaction](Transaction-de)

# Initialisierung
```
PROJ=boooking
PASSW=topsecret
BASE=/home/ws/php/$PROJ
cd $(dirname $BASE)
composer create-project laravel/laravel $PROJ
cd $BASE
composer require laravel/ui
composer require spatie/laravel-permission
php artisan ui bootstrap --auth
dbtool create-db-and-user lrv$PROJ $PROJ "$PASSW"
sed -i -e "s/DB_DATABASE=.*/DB_DATABASE=lrv$PROJ/" \
  -e "s/DB_USERNAME=.*/DB_USERNAME=$PROJ/" \
  -e "s/DB_PASSWORD=.*/DB_PASSWORD=$PASSW/" .env

M_HOST=mail.gmx.net
M_PORT=587
M_USER=example@gmx.de
M_PW=Top.Secret42
sed -i -e "s/MAIL_MAILER=.*/MAIL_MAILER=smtp/" \
  -e "s/MAIL_HOST=.*/MAIL_HOST=$M_HOST/" \
  -e "s/MAIL_PORT=.*/MAIL_PORT=$M_PORT/" \
  -e "s/MAIL_USERNAME=.*/MAIL_USERNAME=$M_USER/" \
  -e "s/MAIL_PASSWORD=.*/MAIL_PASSWORD=$M_PW/" \
  -e "s/MAIL_ENCRYPTION=.*/MAIL_ENCRYPTION=STARTTLS/" \
  -e "s/MAIL_FROM_ADDRESS=.*/MAIL_FROM_ADDRESS=\"$M_USER\"/" .env
```

# Bootstap5
Wir verwenden die CSS-Sammlung Bootstrap5:

- app/Providers/AppServiceProvider.php
```
use Illuminate\Pagination\Paginator;
public function boot()
{
    Paginator::useBootstrapFive();
}
```
## Installation der Icons
```
npm install bootstrap-icons --save-dev
```
- resources/sass/app.scss
```
@import 'bootstrap-icons/font/bootstrap-icons.css';
```

# Installation laraknife
```
BASE_LARAKNIFE=/home/ws/php/laraknife
cd $BASE_LARAKNIFE/scripts
./laraknife-tool.sh install boooking
cd ../../boooking/tools
./laraknife-tool.sh build-links
```

- routes/web.php
```
Route::get('/sproperty-index', [SPropertyController::class, 'viewIndex']);
Route::get('/sproperty-create', [SPropertyController::class, 'viewCreate']);
Route::get('/sproperty-edit/{sproperty}', [SPropertyController::class, 'viewEdit']);
Route::get('/sproperty-delete/{sproperty}', [SPropertyController::class, 'viewDelete']);
Route::post('/sproperty-index', [SPropertyController::class, 'index']);
Route::put('/sproperty-create/{sproperty}', [SPropertyController::class, 'create']);
Route::put('/sproperty-edit/{sproperty}', [SPropertyController::class, 'edit']);
Route::delete('/sproperty-delete/{sproperty}', [SPropertyController::class, 'delete']);
```

# Erzeugen

```
php artisan migrate
npm install
npm run build
php artisan serve
```

