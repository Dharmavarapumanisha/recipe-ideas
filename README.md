# recipe-ideas
# html code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>South Indian Recipe Ideas</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>South Indian Delights</h1>
        <p>Savor the authentic flavors of South India with these recipes!</p>
    </header>
    <div class="container">
        <div class="recipe-grid">
            <div class="recipe-card">
                <h2>Idli</h2>
                <h3>Ingredients:</h3>
                <ul>
                    <li>2 cups idli rice</li>
                    <li>1 cup urad dal</li>
                    <li>1/2 tsp fenugreek seeds</li>
                    <li>Salt to taste</li>
                    <li>Water as needed</li>
                </ul>
                <h3>Instructions:</h3>
                <ol>
                    <li>Soak rice and urad dal with fenugreek seeds separately for 6 hours.</li>
                    <li>Grind them into a smooth batter, mix, and add salt.</li>
                    <li>Ferment the batter overnight (8-10 hours).</li>
                    <li>Pour batter into greased idli molds and steam for 10-12 minutes.</li>
                    <li>Serve hot with sambar and chutney.</li>
                </ol>
            </div>
            <div class="recipe-card">
                <h2>Dosa</h2>
                <h3>Ingredients:</h3>
                <ul>
                    <li>1 cup idli rice</li>
                    <li>1/4 cup urad dal</li>
                    <li>1/4 tsp fenugreek seeds</li>
                    <li>Salt to taste</li>
                    <li>Oil for cooking</li>
                </ul>
                <h3>Instructions:</h3>
                <ol>
                    <li>Soak rice and urad dal with fenugreek seeds for 6 hours.</li>
                    <li>Grind into a smooth batter, add salt, and ferment for 8 hours.</li>
                    <li>Heat a tawa, spread a ladleful of batter thinly in a circle.</li>
                    <li>Drizzle oil and cook until golden brown, flip if needed.</li>
                    <li>Serve with coconut chutney and sambar.</li>
                </ol>
            </div>
            <div class="recipe-card">
                <h2> Vada</h2>
                <h3>Ingredients:</h3>
                <ul>
                    <li>1 cup urad dal</li>
                    <li>1 tsp chopped ginger</li>
                    <li>2 green chilies, finely chopped</li>
                    <li>10-12 curry leaves</li>
                    <li>Salt to taste</li>
                    <li>Oil for deep frying</li>
                </ul>
                <h3>Instructions:</h3>
                <ol>
                    <li>Soak urad dal for 4 hours, then grind into a thick batter.</li>
                    <li>Add ginger, chilies, curry leaves, and salt to the batter.</li>
                    <li>Heat oil in a deep pan.</li>
                    <li>Shape batter into donuts and fry until golden brown.</li>
                    <li>Serve hot with sambar and chutney.</li>
                </ol>
            </div>
            <div class="recipe-card">
                <h2>Chicken Biryani</h2>
                <h3>Ingredients:</h3>
                <ul>
                    <li>2 cups basmati rice</li>
                    <li>500g chicken, cut into pieces</li>
                    <li>1 cup yogurt</li>
                    <li>2 tbsp biryani masala</li>
                    <li>1 large onion, sliced</li>
                    <li>2 tbsp ghee</li>
                    <li>10-12 saffron strands, soaked in warm milk</li>
                    <li>Salt to taste</li>
                </ul>
                <h3>Instructions:</h3>
                <ol>
                    <li>Marinate chicken with yogurt, biryani masala, and salt for 1 hour.</li>
                    <li>Soak rice for 30 minutes, then partially cook and drain.</li>
                    <li>Fry onions in ghee until golden, then cook marinated chicken.</li>
                    <li>Layer rice and chicken in a pot, drizzle with saffron milk.</li>
                    <li>Cook on low heat (dum) for 20-25 minutes. Serve hot.</li>
                </ol>
            </div>
        </div>
    </div>
    <footer>
        <p>&copy; 2025 South Indian Recipe Ideas | Taste the Tradition!</p>
    </footer>
</body>
</html>

# css style code 
body {
    font-family: 'Georgia', serif;
    margin: 0;
    padding: 0;
    background-color: #fff3e0;
    color: #3c2f2f;
}

header {
    background-color: #d81b60;
    color: white;
    text-align: center;
    padding: 2rem;
    border-bottom: 5px solid #fbc02d;
}

h1 {
    margin: 0;
    font-size: 2.8rem;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
}

.recipe-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 25px;
}

.recipe-card {
    background-color: #fff8e1;
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.15);
    padding: 25px;
    border: 2px solid #fbc02d;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.recipe-card:hover {
    transform: scale(1.05);
    box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
}

.recipe-card h2 {
    color: #b71c1c;
    margin-top: 0;
    font-size: 1.8rem;
    border-bottom: 2px dashed #fbc02d;
    padding-bottom: 5px;
}

.recipe-card h3 {
    color: #4a2c2a;
    font-size: 1.2rem;
    margin: 10px 0;
}

.recipe-card ul, .recipe-card ol {
    margin: 10px 0;
    padding-left: 25px;
    line-height: 1.6;
}

footer {
    text-align: center;
    padding: 1.5rem; 
    color: black;
    position:static;
    bottom: 0;
    width: 100%;
    
}
