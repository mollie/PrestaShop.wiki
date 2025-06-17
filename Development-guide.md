## AJAX Front controller creation guidelines

Always extend `AbstractMollieController` instead of `ModuleFrontController` for AJAX controllers:

```php
// Correct way
class YourAjaxController extends AbstractMollieController
{
    // Your controller code
}

// Incorrect way
class YourAjaxController extends ModuleFrontController
{
    // Will return HTTP 500 instead of 200 on ajaxRender()
}
```

### Why?

- Default PrestaShop controllers return HTTP 500 for `ajaxRender()` responses
- `AbstractMollieController` ensures proper HTTP 200 status
- Provides built-in error handling and logging
- Formats JSON responses correctly

### Example

```php
class MollieCustomAjaxModuleFrontController extends AbstractMollieController
{
    public function postProcess()
    {
        try {
            $result = ['success' => true];
            $this->ajaxRender(json_encode($result)); // By default 200 HTTP Status
        } catch (\Throwable $e) {
            $this->ajaxRender('Error processing request');
        }
    }
}
```

Remember: Using `AbstractMollieController` is crucial for maintaining consistent and reliable AJAX functionality across the module.
