# Your-future
Personal Future Profile Enter age, interests, dreams, career ambitions and lifestyle goals. Future Timeline Explore imaginative versions of your life in 1, 5 and 10 years. Meet Your Future Self Read a fictional letter from the person you could become. Dream Roadmap Turn dreams into smaller, practical goals and daily actions.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Your Future Self</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #080b19;
  color: white;
  text-align: center;
}

header {
  padding: 25px;
  color: #c9b7ff;
  letter-spacing: 3px;
}

.hero {
  padding: 65px 20px 35px;
  background:
    radial-gradient(circle at 50% 40%, #493080 0%, #17152f 35%, #080b19 75%);
}

h1 {
  font-size: clamp(38px, 8vw, 68px);
  margin: 15px 0;
  background: linear-gradient(90deg,#fff,#bba0ff,#75d8ff);
  color: transparent;
  background-clip: text;
}

.subtitle {
  color: #c4c5d8;
  line-height: 1.7;
}

button {
  background: linear-gradient(90deg,#8c55ed,#416bdb);
  border: 0;
  color: white;
  padding: 15px 25px;
  border-radius: 30px;
  cursor: pointer;
  font-size: 16px;
  margin-top: 15px;
}

button:hover {
  opacity: .85;
}

.container {
  max-width: 600px;
  margin: 30px auto;
  padding: 25px;
  background: #14182b;
  border: 1px solid #343653;
  border-radius: 18px;
}

input, select, textarea {
  width: 100%;
  padding: 14px;
  margin: 9px 0 18px;
  border: 1px solid #414464;
  border-radius: 9px;
  background: #090d1d;
  color: white;
  font-size: 15px;
}

label {
  display: block;
  text-align: left;
  color: #d7ceff;
}

#result {
  display: none;
  line-height: 1.8;
  text-align: left;
}

#result h2 {
  color: #c5a7ff;
  text-align: center;
}

footer {
  padding: 35px;
  color: #858ba8;
  font-size: 13px;
}
</style>
</head>

<body>

<header>✦ YOUR FUTURE SELF ✦</header>

<section class="hero">
  <p>YOUR JOURNEY STARTS TODAY</p>
  <h1>Meet Your Future Self.</h1>
  <p class="subtitle">
    Imagine the life you dream of.<br>
    Discover who you could become.
  </p>
  <button onclick="document.getElementById('form').scrollIntoView({behavior:'smooth'})">
    Discover My Future →
  </button>
</section>

<section class="container" id="form">
  <h2>Let's imagine your future</h2>
  <p class="subtitle">Tell us a little about yourself.</p>

  <form onsubmit="generateFuture(event)">
    <label>Your name</label>
    <input id="name" placeholder="Enter your name" required>

    <label>Your age</label>
    <input id="age" type="number" min="1" max="120"
      placeholder="Your age" required>

    <label>Your biggest dream</label>
    <textarea id="dream" rows="3"
      placeholder="What do you want to achieve?" required></textarea>

    <label>Your dream career</label>
    <select id="career">
      <option>Entrepreneur</option>
      <option>Software Engineer</option>
      <option>Doctor</option>
      <option>Artist / Creator</option>
      <option>Business Owner</option>
      <option>Other</option>
    </select>

    <label>Look into your future</label>
    <select id="years">
      <option value="1">1 year</option>
      <option value="5">5 years</option>
      <option value="10" selected>10 years</option>
      <option value="20">20 years</option>
    </select>

    <button type="submit">✨ Meet My Future Self</button>
  </form>
</section>

<section class="container" id="result">
  <h2>Your Future Story ✨</h2>
  <div id="story"></div>
  <button onclick="window.print()">Save My Future Story</button>
  <button onclick="location.reload()">Start Again</button>
</section>

<footer>
  Your future isn't written yet. Start creating it today.
  <br><br>
  An imaginative experience, not a prediction.
</footer>

<script>
function generateFuture(event) {
  event.preventDefault();

  const name = document.getElementById("name").value;
  const age = Number(document.getElementById("age").value);
  const dream = document.getElementById("dream").value;
  const career = document.getElementById("career").value;
  const years = Number(document.getElementById("years").value);

  const futureAge = age + years;

  const story = `
    <p>Dear ${name},</p>

    <p>Imagine this. It is ${years} year(s) from today.
    You are now ${futureAge} years old.</p>

    <p>You remember the dreams you once had:
    <strong>${dream}</strong>.</p>

    <p>You have spent time learning, growing and
    working towards becoming a ${career}.</p>

    <p>There have been challenges, unexpected
    opportunities and lessons along the way.
    But you kept moving forward.</p>

    <h3>Your future message</h3>
    <p>"Thank you for believing in yourself.
    Every small step you took mattered.
    Keep dreaming, keep learning and never
    stop becoming a better version of yourself."</p>

    <h3>Your next steps</h3>
    <ol>
      <li>Learn something useful every day.</li>
      <li>Set small goals towards your dream.</li>
      <li>Build good habits and stay consistent.</li>
      <li>Review your progress every month.</li>
    </ol>

    <p><strong>Your future journey starts today, ${name}.</strong></p>
  `;

  document.getElementById("story").innerHTML = story;
  document.getElementById("form").style.display = "none";
  document.getElementById("result").style.display = "block";
  document.getElementById("result").scrollIntoView({
    behavior: "smooth"
  });
}
</script>

</body>
</html>
