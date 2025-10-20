<!DOCTYPE html>
<html lang="en">
<head>

</head>
<body>

<h1>💻 Coding Standards For Python</h1>
<hr>

<h2>🧩 1. Naming Conventions</h2>

<h3>🔤 1.1 Variable Names</h3>
<p>• All variable names should be in lowercase. For multiple words, use underscores in between the words (lower_case_with_underscores).<br>
• Variable names should be meaningful – so anyone reading your code can understand what it does easily.<br>
• For Boolean variables, the variable names should start with is, has, or can to indicate status.</p>

<p><strong>Examples:</strong></p>

```python
product_price = 1500
user_email = "customer@123.com"
is_order_confirmed = True
has_discount = False
```

<hr>

<h3>🔒 1.2 Constants</h3>
<p>• Constants should be written in all capital letters with underscores between words.<br>
• Use them for values that remain constant throughout the project.<br>
• Constants should usually be defined at the top of the module.</p>

<p><strong>Examples:</strong></p>

```python
MAX_CART_ITEMS = 20
FREE_SHIPPING_THRESHOLD = 2000
DEFAULT_CURRENCY = "BDT"
```

<hr>

<h3>⚙️ 1.3 Function and Method Names</h3>
<p>• Function and method names should be lowercase, for more than one word use underscores in between.<br>
• Function names should be descriptive and usually start with a verb.</p>

<p><strong>Examples:</strong></p>

```python
def calculate_total_price(cart_items):
    """Calculate the total price of all items in the cart."""
    return sum(item.price for item in cart_items)
```

<hr>

<h3>📦 1.4 Package and Module Names</h3>
<p>• Packages and modules should have short and simple names.<br>
• Use underscores only when necessary for readability.</p>

<p><strong>Examples:</strong></p>

```text
orders
payments
user_profiles
product_catalog
shopping_cart
```

<hr>

<h3>🏷️ 1.5 Class Names</h3>
<p>• Classes should be named using PascalCase convention (each word starts with a capital letter).<br>
• Class names should represent entities or objects in the system.</p>

<p><strong>Examples:</strong></p>

```python
class Product:
    def __init__(self, name, price, stock):
        self.name = name
        self.price = price
        self.stock = stock


class ShoppingCart:
    def __init__(self, user):
        self.user = user
        self.items = []
```

<hr>

<h3>🚨 1.6 Exception Names</h3>
<p>• Exception classes are also a type of class and should follow PascalCase and end with “Error.”<br>
• Use meaningful names that describe the type of error.</p>

<p><strong>Examples:</strong></p>

```python
class PaymentError(Exception):
    """Raised when a payment fails."""
    pass


class OutOfStockError(Exception):
    """Raised when a product is not available."""
    pass
```

<hr>

<h2>🧱 2. Indentation & Code Structure</h2>
<p>• Always use 4 spaces for indentation.<br>
• Lines should be under 79 characters so the code stays easy to read.<br>
• Use blank lines between sections or functions to make the code look clean.</p>

<p><strong>Example:</strong></p>

```python
if is_order_confirmed and has_payment_completed:
    process_shipment(order_id)
else:
    notify_admin("Order processing issue detected.")
```

<hr>

<h2>🧠 3. General Practices</h2>
<p>• Avoid writing the same code — use functions or modules so you can reuse them.<br>
• Keep each function short and focused on doing just one thing.<br>
• Use try and except to handle errors safely.<br>
• Make sure everyone follows the same naming style and code structure to keep things consistent.<br>
• Write unit tests for all major features like login, checkout, and order processing.</p>

<p><strong>Example:</strong></p>

```python
try:
    number = int(input("Enter a number: "))
    print("You entered:", number)
except ValueError:
    print("That's not a valid number!")
```

</body>
</html>
