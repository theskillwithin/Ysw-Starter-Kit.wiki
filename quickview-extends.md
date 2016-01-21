For implementing QuickView  

The selector you are using with quickview, bring the specificity of this on the item-main.sass to not be under .page-main container.   

then in https://github.com/theskillwithin/Ysw-Starter-Kit/blob/master/assets/css/3-modules/_ysw-quickview-style.scss  
set the #uswQVbox extend to match the selector you used for quickview.  
```
#yswQVbox {
	@extend .main;
```

don't forget assets/ysw/quickview

then in docuement ready
```
Query('#yswQVbox .content').load(function() {
        item_load();  // you will have to re-load any functionality because quickview is not in DOM until load.
    });

    yswQuickView.itemPageTarget = '.main';
    yswQuickView.catTarget = '.page-section .box';
    yswQuickView.buttonText = 'Quick View';
    yswQuickView.fixPos();
    yswQuickView.execute();
```