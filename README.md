import base64

html_content = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <style>
        @page {
            size: A4;
            margin: 20mm;
            background-color: #ffffff;
        }
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 0;
        }
        .header {
            border-bottom: 2px solid #d32f2f;
            margin-bottom: 20px;
            padding-bottom: 10px;
        }
        h1 { color: #d32f2f; font-size: 24pt; margin: 0; }
        h2 { color: #e65100; font-size: 18pt; border-left: 5px solid #e65100; padding-left: 10px; margin-top: 30px; }
        h3 { color: #333; font-size: 14pt; margin-top: 20px; }
        code {
            background-color: #f4f4f4;
            padding: 2px 4px;
            border-radius: 4px;
            font-family: 'Courier New', Courier, monospace;
        }
        pre {
            background-color: #2d2d2d;
            color: #f8f8f2;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;
            font-size: 10pt;
        }
        .badge {
            display: inline-block;
            background: #d32f2f;
            color: white;
            padding: 4px 12px;
            border-radius: 15px;
            font-size: 9pt;
            font-weight: bold;
            margin-bottom: 10px;
        }
        ul { padding-left: 20px; }
        li { margin-bottom: 8px; }
        .footer {
            margin-top: 50px;
            font-size: 9pt;
            color: #777;
            text-align: center;
            border-top: 1px solid #eee;
            padding-top: 20px;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🍕 Deliziosa Project Documentation</h1>
        <div class="badge">Lesson 11: Web Layouts</div>
    </div>

    <p>Welcome to the official documentation for <strong>Deliziosa</strong>, a modern, responsive landing page for a premium pizza shop. This project focuses on semantic HTML5 structure and CSS layout techniques.</p>

    <h2>1. Project Overview</h2>
    <p>Deliziosa is designed to showcase menu items (Margherita, Pepperoni, and Sicilian pizzas) using a clean, user-friendly interface. Key features include:</p>
    <ul>
        <li><strong>Navigation:</strong> Smooth links to Home, Products, and App sections.</li>
        <li><strong>Hero Section:</strong> A high-impact "Love and Passion" introduction.</li>
        <li><strong>Product Catalog:</strong> Detailed cards for signature pizzas.</li>
        <li><strong>Call to Action:</strong> Integrated "Order Now" and "Buy Now" functionality.</li>
    </ul>

    <h2>2. Technical Stack</h2>
    <ul>
        <li><strong>HTML5:</strong> Semantic tags like <code>&lt;header&gt;</code>, <code>&lt;main&gt;</code>, <code>&lt;section&gt;</code>, and <code>&lt;article&gt;</code>.</li>
        <li><strong>CSS3:</strong> Custom styling via <code>lesson11.css</code> (external stylesheet).</li>
        <li><strong>Images:</strong> Combination of external CDN links and Base64 encoded data strings.</li>
    </ul>

    <h2>3. Centering Logic</h2>
    <p>The project utilizes the <code>.centre</code> class to align elements. To ensure images and blocks are perfectly centered, use the following CSS pattern:</p>
    <pre>
.centre {
    display: block;
    margin-left: auto;
    margin-right: auto;
    text-align: center;
}

img.centre {
    max-width: 100%;
    height: auto;
}</pre>

    <h2>4. How to Run</h2>
    <h3>Local Development</h3>
    <ol>
        <li>Save the HTML code provided in your editor as <code>index.html</code>.</li>
        <li>Create a file named <code>lesson11.css</code> in the same folder.</li>
        <li>Open <code>index.html</code> in any modern web browser (Chrome, Firefox, Edge).</li>
    </ol>

    <h2>5. Future Enhancements</h2>
    <ul>
        <li><strong>Flexbox Grid:</strong> Implementing <code>display: flex</code> on the product container to align pizza cards side-by-side.</li>
        <li><strong>Responsive Design:</strong> Adding Media Queries to adjust image sizes for mobile users.</li>
        <li><strong>Interactive Menu:</strong> Adding a shopping cart overlay using JavaScript.</li>
    </ul>

    <div class="footer">
        Generated for the Deliziosa Web Development Course &copy; 2024
    </div>
</body>
</html>
"""

with open("README_Documentation.html", "w") as f:
    f.write(html_content)

from weasyprint import HTML
HTML(filename="README_Documentation.html").write_pdf("Deliziosa_Project_README.pdf")

# Also create the requested Markdown file
readme_md = """# 🍕 Deliziosa - Pizza Shop Landing Page

Welcome to the **Deliziosa** project! This repository contains a structured landing page designed for a high-end pizza restaurant.

## 🚀 Features
- **Semantic HTML5:** Uses proper tags for SEO and accessibility.
- **Product Showcases:** Highlighted sections for Margherita, Pepperoni, and Sicilian pizzas.
- **Responsive Layouts:** Prepared for CSS Grid and Flexbox integration.
- **Call-to-Action:** Clear "Order Now" buttons to drive user engagement.

## 🛠️ File Structure
- `index.html` - The core structure of the website.
- `lesson11.css` - External stylesheet for visual design (to be created/linked).

## 🎨 How to Center Elements
To center images or text blocks, the project uses a utility class `.centre`. 

```css
.centre {
    display: block;
    margin-left: auto;
    margin-right: auto;
    text-align: center;
}