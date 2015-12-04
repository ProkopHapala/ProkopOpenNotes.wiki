# price generating models
see also here http://prokopiny.shoutwiki.com/wiki/Price_generating_model

#$ price in command driven economy

Price depend on supply of comodity:
` price = supply_price_function( supply ) `

the `supply_price_function` should have following properties:

1. It monotonically decrease from maximum for `supply == 0` to  `price == 0` when `supply` goes to infinity 
2. for `supply == 0` there is some finite maximum price `max_price` 
3. It gives some value `price == price_normal` for `supply == normal_supply`

such functions can be:

1. fractional /  Lorenzian like:
   ` max_price / ( 1 + stiffness*(supply**power) ) `

2. expoenential / Gaussian like: 
  ` max_price * exp( -stiffness*(supply**power) ) `
