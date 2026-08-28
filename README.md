# Setup Instructions

## 1. Copy files into your project
Drop each file into the matching path in `E-commerce_project/`:

```
store/models.py
store/admin.py
store/fixtures/products.json
accounts/models.py
accounts/apps.py
accounts/signals.py
accounts/admin.py
cart/models.py
orders/models.py
orders/admin.py
```

## 2. Check settings.py
Make sure these are set:

```python
MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"
```

And in `ecommerce/urls.py` (dev only):

```python
from django.conf import settings
from django.conf.urls.static import static

urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

## 3. Make migrations and migrate
```bash
python manage.py makemigrations accounts store cart orders
python manage.py migrate
```

## 4. Load the product fixture
Your 20 images in `media/products/` already match the `image` paths in the
fixture, so no re-uploading is needed.

```bash
python manage.py loaddata products.json
```

## 5. Create an admin user to manage products/orders
```bash
python manage.py createsuperuser
```

Then visit `/admin/` to see 6 categories and 20 products (Laptops, Mobiles,
Audio, Accessories, Footwear, Clothing) already populated with prices, stock,
and images — plus Profile, Cart, and Order/OrderItem tables ready to store
user and order data.

## Notes
- `accounts.Profile` auto-creates one-to-one with every `User` via a signal
  (stores phone/address for checkout).
- `orders.OrderItem` stores `product_name` and `price` as a snapshot, so past
  orders stay accurate even if a product's price changes later.
- `cart.Cart` supports both logged-in users (`user` FK) and guests
  (`session_key`).
