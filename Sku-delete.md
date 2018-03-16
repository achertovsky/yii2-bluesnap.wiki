```
$sku = Yii::$app->bluesnap->getSkuModel(
    [
        'and',
        ['=', 'sku_id', $skuId],
    ],
    null,
    true
);
if ($sku->deleteSku()) {
    // success
}
```