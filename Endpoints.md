<h1>Item Controller</h1>

<h2>Item/GetAllItems()</h2> 
<ul>
    <li>Type: GET</li>
    <li>Response: Array of Items, empty array if none exist</li>
    <li>Expected input: N/A</li>
    <li>Expected output: JSON Array of all Items in our database</li>
</ul>

<h2>Item/AddItemToCart(cartId, itemId, quantity)</h2>
<ul>
    <li>Type: POST/PUT (depends on your implementation)</li>
    <li>Response: Success/Failure</li>
    <li>Expected input: cartID, productID, quantity</li>
    <li>Expected output: Success if userID exists, productID exists, quantity <= product.Stock</li>
</ul>

<h2>GetCart(cartId)</h2>
<ul>
    <li>Type: GET</li>
    <li>Response: All cart details, including totals</li>
    <li>Expected input: cartID</li>
    <li>Expected output: Array of Products, GetTotals(cartID)</li>
</ul>

<h2>GetTotals(cartId)</h2>
<ul>
    <li>Type: GET</li>
    <li>Response: Regular Total, Bundle Total, Total with Tax</li>
    <li>Expected input: cartID</li>
    <li>Expected output: Decimal array of size 3 with array[0] = Regular Total, array[1] = Bundle Total, and array[3] = total with tax</li>
</ul>

<h2>ProcessPayment(cartId, cardNumber, exp, cardholderName, cvc)</h2>
<ul>
    <li>Type: POST</li>
    <li>Expected input: cartID, cardNumber, exp, cardHolderName, cvc</li>
    <li>Success if all of the inputs are valid, failure otherwise</li>
    <li></li>
</ul>

<h1>Product Controller</h1>


<h1>Inventory Controller</h1>