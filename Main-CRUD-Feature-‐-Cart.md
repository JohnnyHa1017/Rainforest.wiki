### Cart
> Create, Read, Update, Delete

##### Create Cart
- As a logged-in user, I want to be able to add products to my cart.
    - On the `/product/:productId` page, there should be an `'Add to Cart'` button for adding products.

##### Read Cart
- In my navigation bar, I should be able to view my cart in detail (Product(s), Quantity, Subtotal).
    - Clicking on the `'View Cart'` button should redirect me to `/user/:userId/cart`, displaying all items in my cart.

##### Update Cart
- As a logged-in user, I want to update my cart item quantity.
    - Typing in a number into a text box or clicking the `'+/ -'` key and clicking `'Update'` should adjust the quantity and subtotal of my cart.

##### Delete Cart
- While I'm the logged-in user, I want to be able to delete products from my cart with a delete button.
    - Clicking 'Delete' should update the subtotal and remove the item(s) from the cart.
