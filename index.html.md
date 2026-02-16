#   
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Cafe 1923 | Hamtramck Coffee & Books</title>  
      
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">  
      
    <style>  
        :root {  
            --cafe-green: #2e4d3b; /* Extracted from your image trim */  
            --warm-cream: #f9f7f2;  
            --deep-wood: #3d2b1f;  
            --text-gray: #4a4a4a;  
            --white: #ffffff;  
        }  
  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
        body {  
            font-family: 'Inter', sans-serif;  
            background-color: var(--warm-cream);  
            color: var(--text-gray);  
            line-height: 1.7;  
            scroll-behavior: smooth;  
        }  
  
        h1, h2, h3 {  
            font-family: 'Playfair Display', serif;  
            color: var(--deep-wood);  
        }  
  
        /* Hero Section */  
        .hero {  
            height: 90vh;  
            background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)),   
                        url('image.png'); /* Ensure your image is named image.png in the same folder */  
            background-size: cover;  
            background-position: center;  
            display: flex;  
            flex-direction: column;  
            justify-content: center;  
            align-items: center;  
            text-align: center;  
            color: var(--white);  
            padding: 20px;  
        }  
  
        .hero h1 {  
            font-size: clamp(3rem, 8vw, 5rem);  
            color: var(--white);  
            margin-bottom: 10px;  
            text-transform: uppercase;  
            letter-spacing: 4px;  
        }  
  
        .hero p {  
            font-size: 1.25rem;  
            margin-bottom: 30px;  
            max-width: 600px;  
            font-weight: 300;  
        }  
  
        /* Buttons */  
        .cta-group {  
            display: flex;  
            gap: 20px;  
        }  
  
        .btn {  
            padding: 15px 35px;  
            text-decoration: none;  
            font-weight: 600;  
            border-radius: 2px;  
            transition: all 0.3s ease;  
            text-transform: uppercase;  
            font-size: 0.9rem;  
            letter-spacing: 1px;  
        }  
  
        .btn-primary {  
            background-color: var(--cafe-green);  
            color: var(--white);  
        }  
  
        .btn-secondary {  
            border: 1px solid var(--white);  
            color: var(--white);  
        }  
  
        .btn:hover {  
            transform: translateY(-3px);  
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);  
        }  
  
        /* Content Sections */  
        section {  
            padding: 100px 10%;  
            max-width: 1400px;  
            margin: 0 auto;  
        }  
  
        .section-title {  
            font-size: 2.5rem;  
            margin-bottom: 40px;  
            position: relative;  
        }  
  
        .section-title::after {  
            content: '';  
            display: block;  
            width: 60px;  
            height: 3px;  
            background: var(--cafe-green);  
            margin-top: 10px;  
        }  
  
        /* About Grid */  
        .about-container {  
            display: grid;  
            grid-template-columns: 1fr 1fr;  
            gap: 80px;  
            align-items: center;  
        }  
  
        /* Highlights Cards */  
        .highlights {  
            display: grid;  
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));  
            gap: 30px;  
            background: var(--white);  
            padding: 50px;  
            margin-top: 50px;  
            box-shadow: 0 20px 40px rgba(0,0,0,0.03);  
        }  
  
        .card h3 {  
            margin-bottom: 15px;  
            color: var(--cafe-green);  
        }  
  
        /* Hours Table */  
        .hours-box {  
            max-width: 500px;  
            margin: 40px 0;  
        }  
  
        .hours-row {  
            display: flex;  
            justify-content: space-between;  
            padding: 10px 0;  
            border-bottom: 1px solid #e0e0e0;  
        }  
  
        /* Footer */  
        footer {  
            background: var(--deep-wood);  
            color: #a89a8e;  
            padding: 60px 10%;  
            text-align: center;  
        }  
  
        @media (max-width: 768px) {  
            .about-container { grid-template-columns: 1fr; }  
            .hero h1 { font-size: 3rem; }  
            .cta-group { flex-direction: column; width: 100%; }  
        }  
    </style>  
</head>  
<body>  
  
    <header class="hero">  
        <h1>Cafe 1923</h1>  
        <p>Coffee, books, and conversation in the heart of Hamtramck.</p>  
        <div class="cta-group">  
            <a href="#menu" class="btn btn-primary">View Menu</a>  
            <a href="https://maps.google.com" target="_blank" class="btn btn-secondary">Get Directions</a>  
        </div>  
    </header>  
  
    <section id="about">  
        <div class="about-container">  
            <div>  
                <h2 class="section-title">A Neighborhood Original</h2>  
                <p>Cafe 1923 is a neighborhood coffee shop built for conversation, reading, and comfort. With vintage oak shelves, walls of books, and a calm, welcoming atmosphere, it’s a place where regulars meet, students work, and friends catch up.</p>  
                <p style="margin-top: 20px; font-style: italic;">"Come have coffee, and tell us how you’ve been."</p>  
            </div>  
            <div class="highlights">  
                <div class="card">  
                    <h3>Historic Vibe</h3>  
                    <p>Cozy, historic interior with a small-town atmosphere.</p>  
                </div>  
                <div class="card">  
                    <h3>Work & Study</h3>  
                    <p>Free Wi-Fi and plenty of quiet corners for focus.</p>  
                </div>  
                <div class="card">  
                    <h3>Locally Loved</h3>  
                    <p>Handcrafted drinks and simple food for the community.</p>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <section id="hours" style="background: #efece4;">  
        <h2 class="section-title">Visit Us</h2>  
        <p>2272 Holbrook St, Hamtramck, MI 48212</p>  
          
        <div class="hours-box">  
            <div class="hours-row">  
                <span>Monday – Friday</span>  
                <strong>8:00am – 6:00pm</strong>  
            </div>  
            <div class="hours-row">  
                <span>Saturday – Sunday</span>  
                <strong>10:00am – 6:00pm</strong>  
            </div>  
        </div>  
    </section>  
  
    <footer>  
        <p>&copy; 2026 Cafe 1923. Built for the community.</p>  
    </footer>  
  
</body>  
</html>  
