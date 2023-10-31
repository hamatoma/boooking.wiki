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
php artisan make:model SysProp
```
- app/Models/SysProp
```
class SysProp extends Model
{
    use HasFactory;
    // editable fields:
    protected static $fields = ['scope', 'name', 'order', 'shortname', 'value', 'info'];
    protected $fillable = SysProp::fields;

    /**
     * Returns all records from a given $scope.
     */
    public static function byScope(string $scope): array
    {
        $rc = SysProp::where('scope', $scope)->orderBy('order')->get();
        return $rc;
    }
    /**
     * Returns the arrays used for combobox titles and values.
     * @param string $scope Only record matching this scope will be used
     * @param array $titles OUT: contains the text entries of the combobox
     * @param array $value OUT: contains the values of the combobox
     * @param string $titleField name of the table column used for $titles, normally "name"
     * @param string $valueField name of the table column used for $value, normally "id"
     */
    public static function combobox(
        string $scope,
        array &$titles,
        array &$values,
        string $titleField = 'name',
        string $valueField = 'id'
    ) {
        if (in_array($titleField, self::$fillable) && in_array($valueField, self::$fillable)) {
            $recs = SysProp::byScope($scope);
            foreach ($recs as &$rec) {
                array_push($titles, $rec[$titleField]);
                array_push($titles, $rec[$valueField]);
            }
        }
    }
}
```

# Controller SysPropController

```
php artisan make:controller SysPropController
```
- app/Http/Controllers/SysPropController.php
```
class SysProp extends Controller
{
    /**
     * Returns the validation rules
     */
    private function rules(): array
    {
        return [
            'scope' => 'required|alpha',
            'name' => 'required',
            'order' => 'min:0|max:9999',
            'shortname' => 'required|alpha'
        ];
    }
    /**
     * Creates a record of the table SysProps with data from a $request.
     */
    public function createSysProp(Request $request)
    {
        $incomingFields = $request->validate($this->rules());
        $incomingFields['info'] = strip_tags($incomingFields['info']);
        SysProp::create($incomingFields);
        return redirect('/sysprops/index');
    }
    /**
     * Updates the record $sysProp of the table SysProps with data from a $request.
     */
    public function updateSysProp(SysProp $sysProp, Request $request)
    {
        $incomingFields = $request->validate($this->rules());
        $incomingFields['info'] = strip_tags($incomingFields['info']);
        $sysProp->update($incomingFields);
        return redirect('/sysprops/index');
    }
   /**
     * Deletes the record $sysProp from the table SysProps.
     */
    public function deleteSysProp(SysProp $sysProp)
    {
        $sysProp->delete();
        return redirect('/sysprops/index');
    }
}
```

