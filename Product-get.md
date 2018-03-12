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
        } else {
            /* @var $product Product */
            $product = Yii::$app->bluesnap->productModel;
        }
        if ($product->getProduct($productId, true)) {
            //successfully received and saved to db
        } else {
            //validation/get issue occured
        }
```