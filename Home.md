Welcome to the -aircon.inc-website wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Expert HVAC and air conditioning services by Matthew Laws. Reliable installation, maintenance, and repairs for residential and commercial properties.">
    <meta name="keywords" content="HVAC, air conditioning, ventilation, heating, cooling, AC installation, HVAC maintenance, smart climate control, commercial HVAC, indoor air quality">
    <meta name="author" content="#aircon.inc">
    <title>#aircon.inc - HVAC & Air Conditioning Experts</title>
    
    <!-- Google Analytics -->
    <script async src="https://www.googletagmanager.com/gtag/js?id=UA-XXXXX-Y"></script>
    <script>
        window.dataLayer = window.dataLayer || [];
        function gtag(){dataLayer.push(arguments);}
        gtag('js', new Date());
        gtag('config', 'UA-XXXXX-Y');
    </script>
    
    <style>
        body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: url('background.jpg') no-repeat center center fixed; background-size: cover; }
        header { background: rgba(0, 64, 128, 0.9); color: white; padding: 20px; text-align: center; }
        .logo { max-width: 150px; display: block; margin: 0 auto 10px; }
        .container { padding: 20px; max-width: 1200px; margin: auto; background: rgba(255, 255, 255, 0.9); border-radius: 10px; }
        .services { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 20px; }
        .service { background: #f4f4f4; padding: 15px; border-radius: 8px; text-align: center; }
        .service img { max-width: 100%; height: auto; border-radius: 8px; }
        form { background: #fff; padding: 20px; border-radius: 8px; margin-top: 20px; }
        label, input, textarea, button { display: block; width: 100%; margin-top: 10px; }
        footer { background: rgba(0, 64, 128, 0.9); color: white; text-align: center; padding: 10px; margin-top: 20px; }
        .whatsapp-button { position: fixed; bottom: 20px; right: 20px; background: #25D366; color: white; padding: 15px; border-radius: 50px; text-align: center; font-weight: bold; text-decoration: none; }
    </style>
</head>
<body>
    <header>
        <img src="logo.png" alt="#aircon.inc Logo" class="logo">
        <h1>Welcome to #aircon.inc</h1>
        <p>Expert HVAC & Air Conditioning Solutions by Matthew Laws</p>
    </header>
    <div class="container">
        <section>
            <h2>Book an Appointment</h2>
            <form action="submit_booking.php" method="post">
                <label for="name">Name:</label>
                <input type="text" id="name" name="name" required>
                
                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required>
                
                <label for="phone">Phone:</label>
                <input type="text" id="phone" name="phone" required>
                
                <label for="service">Select Service:</label>
                <select id="service" name="service">
                    <option>Air Conditioning Installation</option>
                    <option>HVAC System Design</option>
                    <option>Maintenance & Repairs</option>
                    <option>Ventilation Solutions</option>
                    <option>Commercial HVAC Solutions</option>
                    <option>Smart Climate Control</option>
                </select>
                
                <label for="message">Additional Details:</label>
                <textarea id="message" name="message"></textarea>
                
                <button type="submit">Submit Booking</button>
            </form>
        </section>
        <section>
            <h2>Make a Payment</h2>
            <form action="process_payment.php" method="post">
                <label for="amount">Amount (ZAR):</label>
                <input type="text" id="amount" name="amount" required>
                
                <label for="card">Credit Card Number:</label>
                <input type="text" id="card" name="card" required>
                
                <label for="exp">Expiry Date:</label>
                <input type="text" id="exp" name="exp" placeholder="MM/YY" required>
                
                <label for="cvv">CVV:</label>
                <input type="text" id="cvv" name="cvv" required>
                
                <button type="submit">Pay Now</button>
            </form>
        </section>
    </div>
    <footer>
        <p>Contact us: mattlawless298@gmail.com | Phone: 083 277 0895</p>
        <p>&copy; 2025 #aircon.inc - All Rights Reserved</p>
        <p>Developer: <a href="https://github.com/aremixdj" target="_blank">GitHub.com/aremixdj</a></p>
    </footer>
    
    <a href="https://wa.me/27832770895?text=Hello,%20I%20am%20interested%20in%20your%20HVAC%20services." class="whatsapp-button" target="_blank">WhatsApp Us</a>
</body>
</html>
