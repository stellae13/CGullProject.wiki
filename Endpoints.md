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

## Processing a payment
- Endpoint: /Cart/ProcessPayment
- Type: POST
- Expected input: cartID, cardNumber, exp, cardHolderName, cvc
- Expected output: Success if all of the inputs are valid, failure otherwise

## TODO: Orders
- Endpoint: /Cart/{Id}/Orders


# The Item Controller
## Getting all Items
- Endpoint: /Item/GetAllItems
- Type: GET
- Response: Array of Items, empty array if none exist
- Expected input: N/A
- Expected output: JSON Array of all Items in our database

## Adding an Item to a Cart
- Endpoint: /Item/AddItemToCart
- Type: POST/PUT (depends on your implementation)
- Response: Success/Failure
- Expected input: cartID, productID, quantity
- Expected output: Success if userID exists, productID exists, quantity <= product.Stock


# The Inventory Controller
## Adding a new Item
- Endpoint: /Inventory/AddNewItem

## Updating an Item's stock
- Endpoint: /Inventory/UpdateStock

## Changing an Item's price
- Endpoint: /Inventory/ChangePrice
