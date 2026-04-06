index.html
<!DOCTYPE html>
<html>
<head>
  <title>Home</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<nav>
  <a href="index.html">Home</a>
  <a href="about.html">About</a>
  <a href="contact.html">Contact</a>
  <a href="login.html">Login</a>
  <a href="register.html">Register</a>
</nav>

<h1>Welcome to My Website</h1>
<p>This is the homepage.</p>

</body>
</html>
about.html
<h1>About Page</h1>
<main>
<p>
      This website is a simple portfolio-style project created as part of the
      User-Centric Computing course. It demonstrates basic website structure
      using HTML, CSS, and simple navigation between multiple pages.
    </p>

    <p>
      The goal of this website is to provide users with an easy-to-navigate
      interface while showcasing different sections such as home, about,
      contact, login, and registration pages.
    </p>

    <p>
      This is a skeletal version of the final website and will be improved
      with more content, styling, and functionality in future iterations.
    </p>
  </main>
<a href="index.html">Back to Home</a>
contact.html
<h1>Contact Page</h1>
<form>
  <input type="text" placeholder="Name" required><br>
  <input type="email" placeholder="Email" required><br>
  <textarea placeholder="Message"></textarea><br>
  <button type="submit">Submit</button>
</form>
login.html
<h1>Login</h1>
<form>
  <input type="email" placeholder="Email" required><br>
  <input type="password" placeholder="Password" required><br>
  <button type="submit">Login</button>
</form>
register.html
<h1>Register</h1>
<form>
  <input type="text" placeholder="Name" required><br>
  <input type="email" placeholder="Email" required><br>
  <input type="password" placeholder="Password" required><br>
  <button type="submit">Register</button>
</form>
style.css
body {
  font-family: Arial;
  text-align: center;
}

nav a {
  margin: 10px;
  text-decoration: none;
}
