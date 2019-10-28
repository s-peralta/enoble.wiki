# Bundable Code Snippets

## Display Custom Bundable Code
``{% if request.path contains "bundle" %}
<img src="https://cdn.shopify.com/s/files/1/0087/0078/8800/files/heart_c8041c5a-c224-4d8c-a38d-b2cfccb5c2b1.jpg?90" alt="banner image" />
{% endif %}``

# Sociable Code Snippets

## Make the card slider display one card instead of three(default).

`{% if template contains 'product' %}`
  `<script>`
    `window.enbFbCB = function(slick) {`
      `slick.setOption('slidesToShow', 1, true);`
    `}`
  `</script>`
  `{% endif %}`