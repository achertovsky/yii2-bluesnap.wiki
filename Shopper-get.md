```
/* @var $shopper Shopper */
$shopper = Yii::$app->bluesnap->shopperModel;
$shopper->user_id = $userId;
$shopper->getShopper($shopperId, $userId);
```