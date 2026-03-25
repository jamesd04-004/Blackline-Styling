<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AutoStyle Interiors</title>

<script src="https://js.stripe.com/v3/"></script>

<style>
body {
  margin: 0;
  font-family: Arial;
  background: #0f0f0f;
  color: white;
}

header {
  padding: 15px;
  text-align: center;
  font-size: 22px;
  background: black;
}

.hero {
  padding: 50px 20px;
  text-align: center;
}

.products {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
  padding: 20px;
}

.card {
  background: #1c1c1c;
  padding: 15px;
  border-radius: 10px;
}

.card img {
  width: 100%;
  border-radius: 10px;
}

button {
  width: 100%;
  padding: 12px;
  background: #ff3c00;
  border: none;
  color: white;
  margin-top: 10px;
  font-size: 16px;
}

@media(min-width: 768px){
  .products {
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>
</head>

<body>

<header>AutoStyle Interiors</header>

<section class="hero">
  <h1>Upgrade Your Car Interior</h1>
  <p>Premium accessories for your ride</p>
</section>

<section class="products">

<div class="card">
  <img src="https://via.placeholder.com/300x200">
  <h3>Luxury Seat Covers</h3>
  <p>€49.99</p>
  <button onclick="buy('price_1')">Buy Now</button>
</div>

<div class="card">
  <img src="https://via.placeholder.com/300x200">
  <h3>LED Ambient Lights</h3>
  <p>€29.99</p>
  <button onclick="buy('price_2')">Buy Now</button>
</div>

<div class="card">
  <img src="https://via.placeholder.com/300x200">
  <h3>Steering Wheel Cover</h3>
  <p>€19.99</p>
  <button onclick="buy('price_3')">Buy Now</button>
</div>

</section>

<script>
const stripe = Stripe("YOUR_PUBLISHABLE_KEY");

function buy(priceId) {
  fetch("https://your-server.com/create-checkout-session", {
    method: "POST",
    headers: {"Content-Type": "application/json"},
    body: JSON.stringify({ priceId })
  })
  .then(res => res.json())
  .then(data => {
    stripe.redirectToCheckout({ sessionId: data.id });
  });
}
</script>

</body>
</html>
