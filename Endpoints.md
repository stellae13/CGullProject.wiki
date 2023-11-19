# Cart
## /Cart/GetCart(cartId)
- Type: GET
- Response: All cart details, including totals
- Expected input: cartId
- Expected output: Array of Products, GetTotals(cartID)

## /Cart/CreateNewCart

## /Cart/GetTotals(CartId)
- Type: GET
- Response: Regular Total, Bundle Total, Total with Tax
- Expected input: cartId
- Expected output: Decimal array of size 3 with array[0] = Regular Total, array[1] = Bundle Total, and array[3] = total with tax

## /Cart/ProcessPayment(cartId, cardNumber, exp, cardholderName, cvc)
- Type: POST
- Expected input: cartID, cardNumber, exp, cardHolderName, cvc
- Expected output: Success if all of the inputs are valid, failure otherwise

## /Cart/{Id}/Orders


# Item
## /Item/GetAllItems
- Type: GET
- Response: Array of Items, empty array if none exist
- Expected input: N/A
- Expected output: JSON Array of all Items in our database

## /Item/AddItemToCart
- Type: POST/PUT (depends on your implementation)
- Response: Success/Failure
- Expected input: cartID, productID, quantity
- Expected output: Success if userID exists, productID exists, quantity <= product.Stock


# Inventory
## /Inventory/UpdateStock

## /Inventory/ChangePrice

## /Inventory/AddNewItem
