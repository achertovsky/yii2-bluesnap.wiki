```
/* @var $product Product */
$product = Yii::$app->bluesnap->getProductModel(
    [
        'and',
        ['=', 'product_id', $productId]
    ]
);
if (!empty($product)) {
    $product = reset($product);
}
if ($product->deleteProduct()) {
    //product updated
    echo "deleted\n";
} else {
    //product not updated
}
```