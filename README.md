<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Nearby Diagnostic Finder</title>
    <style>
        /* --- Simple aur Clean Design --- */
        body { font-family: 'Segoe UI', sans-serif; margin: 0; padding: 0; background: #f0f2f5; }
        
        header { background: #007bff; color: white; padding: 15px; text-align: center; }
        
        .controls { padding: 15px; text-align: center; background: white; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
        
        button {
            padding: 10px 20px; background: #28a745; color: white; border: none; 
            border-radius: 5px; cursor: pointer; font-size: 16px; margin: 5px;
        }
        button:hover { background: #218838; }

        select { padding: 10px; border-radius: 5px; border: 1px solid #ccc; }

        #map { height: 300px; width: 100%; display: none; } /* Shuru mein map chhupa rahega */
        
        .results-container { padding: 20px; max-width: 800px; margin: auto; }
        
        .card {
            background: white; border-radius: 8px; padding: 15px; margin-bottom: 15px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1); display: flex; flex-direction: column;
            border-left: 5px solid #007bff;
        }

        .card h3 { margin: 0 0 5px 0; color: #333; }
        .rating { color: #f39c12; font-weight: bold; }
        .address { color: #666; font-size: 14px; margin: 5px 0; }
        .price-info { color: #d9534f; font-weight: bold; font-size: 14px; }
        
        .actions { margin-top: 10px; }
        .btn-call { text-decoration: none; background: #007bff; color: white; padding: 5px 10px; border-radius: 3px; font-size: 14px; }
        .btn-map { text-decoration: none; background: #17a2b8; color: white; padding: 5px 10px; border-radius: 3px; font-size: 14px; margin-left: 10px; }

    </style>
</head>
<body>

<header>
    <h2>🩺 Diagnostic Centre Finder</h2>
    <p>Apne aas-paas jaanch ghar dhundhein</p>
</header>

<div class="controls">
    <button onclick="getLocation()">📍 Mere Aas-Paas Dhundho</button>
    
    <select id="ratingFilter" onchange="filterResults()">
        <option value="0">Sabhi Ratings</option>
        <option value="3">3 Star se upar</option>
        <option value="4">4 Star se upar (Best)</option>
    </select>
</div>

<div id="map"></div>

<div class="results-container" id="resultsList">
    <p style="text-align:center; color:#777;">Apne aas-paas centers dekhne ke liye button dabayein...</p>
</div>

<script src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY&libraries=places"></script>

<script>
    let map;
    let service;
    let infowindow;
    let allResults = [];

    function getLocation() {
        if (navigator.geolocation) {
            document.getElementById('resultsList').innerHTML = '<p style="text-align:center;">Location trace kar raha hoon...</p>';
            navigator.geolocation.getCurrentPosition(showPosition, showError);
        } else {
            alert("Aapka browser Geolocation support nahi karta.");
        }
    }

    function showPosition(position) {
        const userLocation = new google.maps.LatLng(position.coords.latitude, position.coords.longitude);

        // Map Initialize (Hidden but needed for API)
        map = new google.maps.Map(document.getElementById('map'), {
            center: userLocation,
            zoom: 15
        });

        const request = {
            location: userLocation,
            radius: '5000', // 5km ke dayre mein
            keyword: 'diagnostic center', // Search term
            type: ['health']
        };

        service = new google.maps.places.PlacesService(map);
        service.nearbySearch(request, callback);
    }

    function callback(results, status) {
        if (status == google.maps.places.PlacesServiceStatus.OK) {
            allResults = results; // Save for filtering
            displayResults(results);
        } else {
            document.getElementById('resultsList').innerHTML = '<p style="text-align:center;">Koi Diagnostic Center nahi mila ya API Key missing hai.</p>';
        }
    }

    function displayResults(places) {
        const list = document.getElementById('resultsList');
        list.innerHTML = ""; // Clear list

        // Distance ke hisaab se sort karna (Google default pass wale deta hai, par hum ensure karenge)
        // Note: Exact distance calculation ke liye geometry library chahiye, ye simple listing hai.

        if(places.length === 0) {
            list.innerHTML = "<p>Is filter ke hisaab se koi center nahi mila.</p>";
            return;
        }

        places.forEach(place => {
            // Rating check
            const rating = place.rating ? place.rating : "N/A";
            const totalRatings = place.user_ratings_total ? `(${place.user_ratings_total})` : "";
            
            // Card HTML
            const card = document.createElement('div');
            card.className = 'card';
            card.innerHTML = `
                <h3>${place.name}</h3>
                <div class="rating">⭐ ${rating} ${totalRatings}</div>
                <div class="address">📍 ${place.vicinity}</div>
                <div class="price-info">💰 Rate List: Call to enquire</div>
                <div class="actions">
                    <a href="https://www.google.com/maps/search/?api=1&query=${place.place_id}" target="_blank" class="btn-map">🗺️ Map par dekhein</a>
                </div>
            `;
            list.appendChild(card);
        });
    }

    function filterResults() {
        const filterVal = document.getElementById('ratingFilter').value;
        const filtered = allResults.filter(place => {
            return (place.rating || 0) >= filterVal;
        });
        displayResults(filtered);
    }

    function showError(error) {
        alert("Location error: " + error.message);
    }
</script>

</body>
</html>
