# smart-orientation-app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Smart Orientation App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background: linear-gradient(135deg, #2b5876, #4e4376);
      color: white;
      margin: 0;
      padding: 0;
    }
    .container {
      padding: 20px;
    }
    .card {
      background: rgba(255, 255, 255, 0.1);
      border-radius: 15px;
      padding: 20px;
      margin: 20px;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.2);
    }
    .feature {
      font-size: 1.4em;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Smart Orientation App</h1>
    <p>Rotate your device to explore features</p>
    <div id="output" class="card feature">Waiting for device orientation...</div>
  </div>

  <script>
    const output = document.getElementById('output');
    const API_KEY = "76fb51bd3cf66621ce39ca985df5aba1";

    // Function to fetch weather
    function fetchWeather(lat, lon) {
      fetch(`https://api.openweathermap.org/data/2.5/weather?lat=${lat}&lon=${lon}&appid=${API_KEY}&units=metric`)
        .then(res => res.json())
        .then(data => {
          output.innerHTML = `
            <div class="card">
              <h2>📍 ${data.name}</h2>
              <p>🌡 ${data.main.temp}°C</p>
              <p>🌥 ${data.weather[0].description}</p>
            </div>
          `;
        })
        .catch(() => {
          output.innerHTML = `<p>Failed to fetch weather data.</p>`;
        });
    }

    // Detect orientation
    window.addEventListener('deviceorientation', (event) => {
      let beta = event.beta; // front-back tilt
      let gamma = event.gamma; // left-right tilt

      if (beta > 45) {
        // Portrait mode feature
        let time = new Date().toLocaleTimeString();
        output.innerHTML = `<p>⏳ Current Time: ${time}</p>`;
      } else if (gamma > 45) {
        output.innerHTML = `<p>⏱ Stopwatch Mode</p>`;
      } else if (gamma < -45) {
        // Weather mode
        if (navigator.geolocation) {
          navigator.geolocation.getCurrentPosition(pos => {
            fetchWeather(pos.coords.latitude, pos.coords.longitude);
          }, () => {
            output.innerHTML = `<p>Location access denied.</p>`;
          });
        } else {
          output.innerHTML = `<p>Geolocation not supported.</p>`;
        }
      }
    });
  </script>
</body>
</html>
