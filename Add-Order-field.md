## Requirments:
Make sure these files exists:
 * `app/Traits/THasOrderColumn.php`
 * Composer package `codi/inline-select`
 * Add `order` column to the model table

---

## Step 1:
Add this property to the resource:
```php
    /**
     * Reset order by.
     *
     * @example [[ 'id', 'asc' ]]|[[ 'id' ], [ 'name', 'asc' ]]|'id'|null
     *
     * @var string|array|null
     */
    public static $order_by = [[ 'order',  'desc']];
```

## Step 2:
Use this field:
```php
    \Codi\InlineSelect\InlineSelect::customized([
        'name' => static::$model::trans('order'),
        'attribute' => static::$model::getOrderColumnName(),
        'options' => $this->getOrderDropDownOptions(
                                true,
                                /* your custom query*/
                           ),
        'default' => fn() => head(
                                      $this->getOrderDropDownOptions(
                                              false,
                                              /* your custom query*/
                                          )
                                 ),
    ])
    ->onlyOnIndex(),
```

## Step 3:
Add this trait to the model:
```php
use \App\Traits\THasOrderColumn;
```

## Step 4:
Add this to the model Observer in saving method (model with soft delete):
```php
    public function saving(Model $model)
    {
        // example 1
        $model->order ??= last(getOrderDropDownOptions($model, $model::query()->withTrashed()));
        // example 2
        $model->order ??= doubleval(\App\Models\Model::withTrashed()->getCountBySupplier($model->supplier_id)) + 1;
    }
```

## Note:
 * No need to add `order` to $fillable property.
 * 

