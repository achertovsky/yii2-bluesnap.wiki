```
/* @var $product Product */
$product = Yii::$app->bluesnap->productModel;
$product->defineMinimalRequirements('product'.rand(0, 100), "Just another test product");
if ($product->createProduct()) {
    //product created
    echo $product->product_id;
} else {
    //no product created
}
```