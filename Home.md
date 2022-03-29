Welcome to the Code-for-Ajax-add-to-cart-after-add-product-then-proceed-to-cart-page- wiki!

function change_view_cart( $params, $handle )				
{				
switch ($handle) {				
case 'wc-add-to-cart':				
$params['i18n_view_cart'] = "Proceed to Cart"; //chnage Name of view cart button				
$params['cart_url'] = "https://WebsiteUrl.com/cart/"; //change URL of view cart button				
break;				
}				
return $params;				
}				
add_filter( 'woocommerce_get_script_data', 'change_view_cart', 10,2 );	
			