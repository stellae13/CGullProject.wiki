# The Admin Controller
## Getting all of the Admins
- Endpoint: /Admin/GetAllAdmins
- Type: GET
- Expected input: none
- Expected output: JSON Array of all Admins in our database  

## Logging in 
- Endpoint: /Admin/Login
- Type: Post
- Expected input: The username and password of an admin 
- Expected output: Either a success (0) or an error code     

## Adding an Admin 
- Endpoint: /Admin/AddAdmin
- Type: Put
- Expected input: The username and password of a current admin and the new username and password 
- Expected output: Either a success (0) or an error code  

# The Cart Controller
## Getting Cart details
- Endpoint: /Cart/GetCart
- Type: GET
- Expected input: cartId
- Expected output: Array of Products, GetTotals(cartID)  

## Adding an Item to Cart
- Endpoint: /Cart/AddItemToCart
- Type: Post
- Expected input: cartID, itemID, quantity
- Expected output: Success/Failure

## Adding an Item to Cart
- Endpoint: /Cart/RemoveItemToCart
- Type: Remove
- Expected input: cartID, itemID
- Expected output: Success/Failure

## Creating a Cart
- Endpoint: /Cart/CreateNewCart
- Type: POST
- Expected input: The name to be associated with the Cart
- Expected output: Success/Failure

## Getting Cart totals
- Endpoint: /Cart/GetTotals
- Type: GET
- Response: Regular Total, Bundle Total, Total with Tax
- Expected input: cartId
- Expected output: Decimal array of size 3 with array[0] = Regular Total, array[1] = Bundle Total, and array[3] = total with tax

## Processing a payment
- Endpoint: /Cart/ProcessPayment
- Type: POST
- Expected input: cartID, cardNumber, exp, cardHolderName, cvc
- Expected output: Success/Failure

## Get the Orders associated with a Cart
- Endpoint: /Cart/{Id}/Orders
- Type: Get
- Expected input: cartID
- Expected output: JSON array of all of this cart's past orders  

# The Inventory Controller
## Getting all Items
- Endpoint: /Inventory/GetInventory
- Type: GET
- Expected input: N/A
- Expected output: JSON Array of all Items in our database    

## Updating an Item's stock
- Endpoint: /Inventory/UpdateStock
- Type: POST
- Expected input: The number to change the quantity by. A positive number will add to the stock while a negative number will subtract.
- Expected output: Success/Failure

## Adjust the Stock of an item in inventory
- Endpoint: /Inventory/UpdateStock
- Type: Put
- Expected input: itemId, amount
- Expected output: Success/Failure

## Changing an Item's price
- Endpoint: /Inventory/ChangePrice
- Type: POST
- Expected input: The new price for the Item. This will set the MSRP and SalePrice.
- Expected output: Success/Failure

## Adding a new Item
- Endpoint: /Inventory/AddNewItem
- Type: POST
- Expected input: Contents of an Item
- Expected output: Success/Failure

## Get all items that are on sale 
- Endpoint: /Inventory/GetAllSalesItems
- Type: Get
- Expected input: N/A
- Expected output: JSON array of all of the sales items  

## Change Sale Status of item in inventory
- Endpoint: /Inventory/ChangeSaleStatus
- Type: Put
- Expected input: itemId, True/False
- Expected output: Success/Failure

# The Item Controller
## Getting an Item by Id
- Endpoint: /Item/GetById
- Type: GET
- Expected input: A string of Item Ids separated by '&'
- Expected output: An array of Items that match the given Id  

## Searching for Items with keywords
- Endpoint: /Item/GetByKeyword
- Type: GET
- Expected input: A string of keywords separated by '&'
- Expected output: An array of Items related to the keywords

## Getting a Bundle
- Endpoint: /Item/GetBundleProducts
- Type: GET
- Expected input: An Id of a Bundle
- Expected output: An array of the Items in the Bundle with Id

## Getting an Item's image
- Endpoint: /Item/Image/{id}
- Type: GET
- Expected input: Id of the Item
- Expected output: The Item's associated image

## Getting Items in a specific Category
- Endpoint: /Item/Category/{id}
- Type: GET
- Expected input: Id of the Category
- Expected output: An array of Items in the Category

## Getting the Categories
- Endpoint: /Item/Category
- Type: GET
- Expected input: None
- Expected output: An array of all Categories

## Getting an Item's Reviews
- Endpoint: /Item/{id}/Review
- Type: GET
- Expected input: Id of the Item
- Expected output: An array of Reviews for the Item

## Creating a Review for an Item
- Endpoint: /Item/{id}/Review
- Type: POST
- Expected input: Id of the Item, contents of the Review
- Expected output: Success/Failure

![image](https://github.com/stellae13/CGullProject/assets/69994403/1f3594ed-6704-4eb0-8867-f2b0c4f89462)

