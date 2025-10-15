<style src="./annotationLayer.css"></style>
<script>

	import componentFactory from './componentFactory.js'

	if ( import.meta.env.VUE_ENV !== 'server' ) {

		import pdfjsWrapper from './pdfjsWrapper.js';
		import PDFJS from 'pdfjs-dist/es5/build/pdf.js';
		
        var component = componentFactory(pdfjsWrapper(PDFJS));
	} else {

		var component = componentFactory({});
	}

	export default component;
</script>
