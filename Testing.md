# Binge Shopper
* Binge Shopper is an android based application that connect sellers to large number of buyers and provide buyers with large number of products to choose from. 
* The application enable sellers to list their products on an online platform through a dashboard.
* The buyer can search through a range of products available online listed by various seller. If a buyer likes a product, they can either add it into their wish list or can buy that product.

## Links

The apk for our android application can be found below:
https://drive.google.com/file/d/1kk71mGmVR5KHujoOHG7NE5IJaQAxJV1u/view?usp=sharing

The project video can be found below: 
https://youtu.be/AWiosktLPuk

This page lists detailed steps for testing the Binge Shopper application. 

## User Types
* Admin: App has an admin user. Admin has the authority to approve/reject a buyer or seller.
Admin can also delete a buyer or seller's account. Admin can also delete any product in the wishlist as well as order placed by buyer.
* Buyer: Buyer will be able to search for products, add products to wishlist, place an order, give product and seller reviews.
* Seller: Seller can search for products, and add products to their inventory along with their price.
* Anonymous User: Anonymous user can browse and search products and get product reviews, but won't be able to buy, add products to wishlist and place an order. In order to do these actions, user needs to register an account and login.

## User Account Credentials
1. admin/admin - user with admin role
2. alice/alice - buyer
3. bob/bob - seller
4. anonymous

## User related to another user

### Buyer(alice) buys product from seller(bob):

**Pre-requisite**:
Add product in seller's(bob) inventory
* Login as bob with its username and password.
* Search for a product to add to the inventory e.g.- bose headphones.
* Select quantity and price, and click "Add to Inventory".
* Logout from the application.

**Steps**:
* Login as buyer(alice) with its username and password.
* Search for the same product that was added in bob's inventory.
* Select desired quantity and the seller(if available).
* Then, click "Add to cart".
* Navigate to cart on the left panel, then click "Place Order".
* Order placed successfully message pops up.

### Buyer(alice) reviews seller(bob):

**Pre-requisite**:
alice should have bought product sold by bob

**Steps**:
* Login as buyer(alice) with its username and password.
* Search for the product in bob's inventory.
* Place an order for the same product.
* Navigate to Order History, and go to to the just placed order and click on "Seller Review" and provide review.

### Admin(admin) approves/disapproves/delete buyer/seller:
**Steps**:
* Login as Admin with its username and password.
* A list of all sellers and buyers is displayed.
* Move approval bar to left for disapproval and right for approval.

## User searches for list of domain objects that match a criteria

### Buyer/Seller/Anonymous user searches for product
* Go to homepage as an anonymous user.
* Search for the desired product, e.g. iphone8.
* A list of search result matching the query is displayed.

## User views details of a particular domain object listed in the search results

### Buyer/Seller/Anonymous views product details from search results
* Go to homepage as an anonymous/buyer/seller.
* Search for the desired product, e.g. bose quiet comfort 35.
* A list of search result matching the query is displayed.
* Selecting the desired product from the search result navigates to the product page.
* Product page lists product description along with reviews.

## User views all domain objects related to the user

* Buyer(alice) can see his profile details, products added to wishlist, add products to cart, place an order.
* Seller(bob) can see his profile details, products in the inventory..
* Admin(admin) can approve/unapprove users and delete seller inventory, buyer's wishlist and orders from the application.

## User views all other users related to the user
* Admin(admin) can see the list of users to be approved/unapproved or deleted.
* Buyer(alice) can see the list of products sold by different seller.

## User related to a domain object

### Buyer adds product to wishlist
* Login as buyer(alice) with its username and password.
* Search for the product in bob's inventory.
* Click star button, to add product to wishlist.
* On the left panel, click on wishlist to view the products added.

### Buyer adds product to cart
* Login as buyer(alice) with its username and password.
* Search for the product in bob's inventory.
* Choose the desired quantity and the seller(if available).
* Click add to cart button, to add product to cart.
* On the left panel, click on cart to view the products added.

### Buyer places an order
* Login as buyer(alice) with its username and password.
* Search for the product in bob's inventory.
* Choose the desired quantity and the seller(if available).
* Click add to cart button, to add product to cart.
* On the left panel, click on cart to view the products added.
* In the cart, click on "Place Order".

### Seller adds product to inventory
* Login as seller(bob) with its username and password.
* Search for the product using the search bar at the top.
* Select the desired product from the search result, add quantity and price and click "Add to Inventory".
* On the left panel, click on inventory to view the products added.

### Buyer/Seller updates profile
* Login as buyer(alice)/seller(bob) with its username and password.
* On the left panel, click on profile.
* Update the user fields and click "Update Profile".
* On the left panel, click on Home and then Profile again to see the updated fields.

## Domain object related to another domain object
* Product is added/removed from the wishlist by the buyer (steps provided above)
* Product review for a particular product posted by buyer (steps provided above)
* Product is added to the inventory of the seller (steps provided above)
* List of Products in an placed order(steps provided above).

## Admin(admin) approves Seller/Buyers
* Login as admin with a username and password.
* Admin can approve a buyer or a seller.

## Admin(admin) lists all users
* Login as admin with a username and password.
* Admin can see a list of all approved/unapproved users using the application.

## Admin(admin) can remove a user
* Login as admin with a username and password
* Admin see a list of users, except admin, and their respective approval status.
* Admin can delete any user by clicking on the delete icon on the right.