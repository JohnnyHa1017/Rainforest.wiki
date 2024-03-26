### Reviews
> Create, Read, Update, Delete

##### Create Review
- As a logged-in user, I want to be able to create a review upon a product.
- If I have purchased the item, my Review will be marked as 'Verified Purchase'
- On the `/product/:productId` page, there should be a 'Create Review' button prompting a new review window.
    - The review window should allow me to input a review rating and description.

##### Read Reviews
- As a user I want to be able to view all reviews of a product, regardless if I'm logged in or out.
    - When I am on the `/product/:productId` page, I should be able to view the product in detail along with all its reviews.

##### Update Review
- As a logged-in user and owner of my review, I want to have the ability to update my existing review by clicking an 'Edit' button.
- When I am on the `/product/:productId` page, I can click on an 'Edit' button associated with my review to make changes.

##### Delete Review
- As a logged-in user, I want to delete my existing review by clicking a 'Delete' button.
    - A `'Delete'` button next to my review should allow me to remove it from the product page.