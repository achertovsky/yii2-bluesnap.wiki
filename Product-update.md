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
$product->product_name = $product->product_name." (last edit ".Yii::$app->formatter->asDatetime(time()).")";
if ($product->updateProduct()) {
    //product updated
} else {
    //product not updated
}
```