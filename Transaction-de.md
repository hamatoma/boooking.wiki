- [Protokoll Entstehung](Entstehung)
- [Modul Transaction](Transaction-de)

# Modell Transaction
```
php artisan make:migration create_transactions_table
```
- database/migrations/xxxxx_create_transactions_table.php
```
    public function up(): void
    {
        Schema::create('transactions', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('title');
            $table->date('date');
            $table->decimal('amount', 10, 2);
            $table->foreignId('category_id')->constrained();
            $table->text('description');
        });
    }
```