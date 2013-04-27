<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>
   <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
	<link href='https://apps.aurin.org.au/assets/js/extjs-4.1.0/resources/css/ext-all.css' rel='stylesheet' type='text/css' />
	<script src="https://apps.aurin.org.au/assets/js/extjs-4.1.0/ext-all.js"></script>
   <!-- <script type="text/javascript" src="../../../../../../src/main/js/aura/ux/slider/Single.js"></script>-->
	<script type="text/javascript" src="../../../../../../src/main/js/aura/ux/slider/Tip.js"></script>
	
	<script type="text/javascript">

		Ext.onReady(function(){
					
			Ext.Loader.setConfig(
			{  enabled: true,
				paths: {
					'Aura.ux': '../../../../../../src/main/js/aura/ux'
				}
			});
						
			var slider = new Ext.create('Aura.ux.slider.Single', {
			width: 214,
			value : 10,
			minValue: 0,
			maxValue: 100,
			renderTo: 'basic-slider',
			plugins: [Ext.create('Aura.ux.slider.Tip')],
			animate: false
			});
		});

	</script>
</head>

<body>
    </br>
    <div id="basic-slider"></div>
    <br/>    
</body>
</html>
