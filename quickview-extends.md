For implementing QuickView  

The selector you are using with quickview, bring the specificity of this on the item-main.sass to not be under .page-main container.   

then in _ysw-quickview-styles.scss set the #uswQVbox extend to match the selector you used for quickview.  
```
#yswQVbox {
	@extend .main;
```