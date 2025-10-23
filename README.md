<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Evergreen Credit Solutions</title>
<style>
    body {
        font-family: Arial, sans-serif;
        margin: 0;
        padding: 0;
        background-color: #f5f7fa;
        color: #333;
    }
    header {
        background-color: #1e3a8a;
        color: white;
        text-align: center;
        padding: 50px 20px;
    }
    header h1 {
        margin: 0;
        font-size: 2.5em;
    }
    header p {
        font-size: 1.2em;
        margin-top: 10px;
    }
    .container {
        max-width: 600px;
        margin: 40px auto;
        padding: 20px;
        background-color: white;
        border-radius: 10px;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    .contact-info {
        text-align: center;
        margin-bottom: 30px;
    }
    .contact-info p {
        margin: 5px 0;
    }
    form {
        display: flex;
        flex-direction: column;
    }
    input, textarea {
        padding: 12px;
        margin: 10px 0;
        border: 1px solid #ccc;
        border-radius: 5px;
        font-size: 1em;
    }
    button {
        background-color: #1e3a8a;
        color: white;
        border: none;
        padding: 15px;
        border-radius: 5px;
        font-size: 1.1em;
        cursor: pointer;
    }
    button:hover {
        background-color: #374ac3;
    }
    footer {
        text-align: center;
        padding: 20px;
        font-size: 0.9em;
        color: #555;
    }
</style>
</head>
<body>

<header>
    <h1>Evergreen Credit Solutions</h1>
    <p>Empowering individuals and businesses with transparent, flexible, and reliable financial solutions to achieve their goals.</p>
</header>

<div class="container">
    <div class="contact-info">
        <p>📧 <a href="mailto:creditsolutionsevergreen@gmail.com">creditsolutionsevergreen@gmail.com</a></p>
        <p>📞 +1 (620) 606‑0091</p>
    </div>

    <form id="contactForm">
        <input type="text" name="name" placeholder="Your Name" required>
        <input type="email" name="email" placeholder="Your Email" required>
        <input type="text" name="phone" placeholder="Your Phone Number" required>
        <textarea name="message" placeholder="Your Message" rows="5" required></textarea>
        <button type="submit">Start Your Financial Journey Today</button>
    </form>
</div>

<footer>
    Thank you for choosing Evergreen Credit Solutions. We look forward to supporting your financial growth.
</footer>

<script>
document.getElementById('contactForm').addEventListener('submit', function(e) {
    e.preventDefault();
    
    const formData = new FormData(this);
    const data = {
        name: formData.get('name'),
        email: formData.get('email'),
        phone: formData.get('phone'),
        message: formData.get('message')
    };

    // Send email using Formspree or similar service
    fetch('https://formspree.io/f/your-form-id', {
        method: 'POST',
        headers: { 'Accept': 'application/json' },
        body: JSON.stringify(data)
    })
    .then(response => {
        if(response.ok) {
            alert('Thank you! Your message has been sent.');
            document.getElementById('contactForm').reset();
        } else {
            alert('Oops! There was a problem sending your message.');
        }
    })
    .catch(error => {
        alert('Oops! There was a problem sending your message.');
    });
});
</script>

</body>
</html>
