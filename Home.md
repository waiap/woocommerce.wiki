# Plugin del Payment Wall para WooCommerce

## FAQ

**P1: Los elementos del Payment Wall no se ven con el 'theme' de wordpress Kava**

**R1: Añadir el siguiente CSS personalizado en Wordpress**

```
.wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce * {
    display: block;
}
 
.wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce > input, .wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce > label {
    display: inline-block;
}
 
.wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce #pwall-wrapper .pwall-header,
.wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce .pwall-main-loader {
    display: flex;
}
 
.wc_payment_methods li.wc_payment_method.payment_method_waiap_woocommerce #pwall-wrapper .pwall-modal.pwall-ko {
    display: grid;
}
```