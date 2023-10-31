- [Protokoll Entstehung](Entstehung)
- [Modul Transaction](Transaction-de)

# Zielsetzung
Das Modul SysProps definiert Konfigurationsdaten.

Es gibt Bereiche (Scopes), dem mehrere Objekte mit Namen, Kurznamen, Reihenfolge, Wert und Info zugeordnet sind.

# Erzeugung DB-Tabelle
```
php artisan make:migration create_sysprops_table
```
- database/migrations/xxxx_create_sysprops_table.php
```
   public function up(): void
    {
       Schema::create('sysprops', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('scope');
            $table->string('name');
            $table->integer('order');
            $table->string('shortname');
            $table->string('value');
            $table->string('info');
        });
    }
```
# Modell SysProp
```
php artisan make:model SysProps
```
- app/Models/SysProps
```
class SysProp extends Model
{
    use HasFactory;
    // editable fields:
    protected $fillable = ['scope', 'name', 'order', 'shortname', 'value', 'info'];
}
```

# Controller SysProp

```
php artisan make:controller SysProp
```
- app/Http/Controllers/SysProp.php
```

```

