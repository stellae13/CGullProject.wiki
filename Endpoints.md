# The Cart Controller
## Getting Cart details
- Endpoint: /Cart/GetCart
- Type: GET
- Response: All cart details, including totals
- Expected input: cartId
- Expected output: Array of Products, GetTotals(cartID)


## Getting Cart totals
- Endpoint: /Cart/GetTotals
- Type: GET
- Response: Regular Total, Bundle Total, Total with Tax
- Expected input: cartId
- Expected output: Decimal array of size 3 with array[0] = Regular Total, array[1] = Bundle Total, and array[3] = total with tax

## Creating a Cart
- Endpoint: /Cart/CreateNewCart
- Type: POST
- Expected input: The name to be associated with the Cart
- Expected output: Success/Failure

## Processing a payment
- Endpoint: /Cart/ProcessPayment
- Type: POST
- Expected input: cartID, cardNumber, exp, cardHolderName, cvc
- Expected output: Success/Failure

## TODO: Orders
- Endpoint: /Cart/{Id}/Orders


# The Item Controller
## Getting all Items
- Endpoint: /Item/GetAllItems
- Type: GET
- Expected input: N/A
- Expected output: JSON Array of all Items in our database

## Getting an Item by Id
- Endpoint: /Item/GetById
- Type: GET
- Expected input: A string of Item Ids separated by '&'
- Expected output: An array of Items that match the given Ids

## Adding an Item to a Cart
- Endpoint: /Item/AddItemToCart
- Type: POST
- Expected input: cartID, productID, quantity
- Expected output: Success/Failure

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

## Getting the Categories
- Endpoint: /Item/Category
- Type: GET
- Expected input: None
- Expected output: An array of all Categories

## Getting Items in a specific Category
- Endpoint: /Item/Category/{id}
- Type: GET
- Expected input: Id of the Category
- Expected output: An array of Items in the Category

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

# The Inventory Controller
## Adding a new Item
- Endpoint: /Inventory/AddNewItem
- Type: POST
- Expected input: Contents of an Item
- Expected output: Success/Failure

## Updating an Item's stock
- Endpoint: /Inventory/UpdateStock
- Type: POST
- Expected input: The number to change the quantity by. A positive number will add to the stock while a negative number will subtract.
- Expected output: Success/Failure

## Changing an Item's price
- Endpoint: /Inventory/ChangePrice
- Type: POST
- Expected input: The new price for the Item. This will set the MSRP and SalePrice.
- Expected output: Success/Failure
