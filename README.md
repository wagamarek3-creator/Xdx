<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ciekawy Świat - Blog o Sukcesie i Ciekawostkach</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-gray-100 text-gray-800 font-sans">
  <!-- Nagłówek -->
  <header class="bg-white shadow-md sticky top-0 z-50">
    <div class="container mx-auto flex justify-between items-center p-4">
      <h1 class="text-2xl font-bold text-indigo-600">Ciekawy Świat</h1>
      <nav class="space-x-6">
        <a href="#home" class="hover:text-indigo-600">Strona Główna</a>
        <a href="#articles" class="hover:text-indigo-600">Artykuły</a>
        <a href="#about" class="hover:text-indigo-600">O mnie</a>
        <a href="#contact" class="hover:text-indigo-600">Kontakt</a>
      </nav>
    </div>
  </header>

  <!-- Hero section -->
  <section id="home" class="bg-indigo-600 text-white text-center py-20">
    <h2 class="text-4xl font-bold mb-4">Odkrywaj ciekawostki i sekrety sukcesu</h2>
    <p class="text-lg max-w-2xl mx-auto">Dowiedz się, jak świat działa naprawdę i poznaj sposoby, które pomogą Ci zbliżyć się do finansowej niezależności.</p>
  </section>

  <!-- Artykuły -->
  <section id="articles" class="container mx-auto py-16 px-4">
    <h3 class="text-3xl font-bold text-center mb-10">Najnowsze artykuły</h3>
    <div class="grid md:grid-cols-3 gap-8">
      <!-- Artykuł 1 -->
      <div class="bg-white rounded-2xl shadow-md p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">5 nawyków milionerów</h4>
        <p class="text-gray-600 mb-4">Poznaj codzienne rutyny, które odróżniają ludzi bogatych od reszty świata.</p>
        <a href="#" class="text-indigo-600 font-semibold">Czytaj więcej →</a>
      </div>
      <!-- Artykuł 2 -->
      <div class="bg-white rounded-2xl shadow-md p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">Najdziwniejsze fakty o świecie</h4>
        <p class="text-gray-600 mb-4">Czy wiesz, że istnieje jezioro, które gotuje się samo z siebie? Zobacz więcej niezwykłych zjawisk.</p>
        <a href="#" class="text-indigo-600 font-semibold">Czytaj więcej →</a>
      </div>
      <!-- Artykuł 3 -->
      <div class="bg-white rounded-2xl shadow-md p-6 hover:shadow-xl transition">
        <h4 class="text-xl font-semibold mb-2">Psychologia bogactwa</h4>
        <p class="text-gray-600 mb-4">Jak myślą milionerzy? Dowiedz się, jak zmienić swoje podejście do pieniędzy.</p>
        <a href="#" class="text-indigo-600 font-semibold">Czytaj więcej →</a>
      </div>
    </div>
  </section>

  <!-- O mnie -->
  <section id="about" class="bg-gray-200 py-16 px-4">
    <div class="container mx-auto max-w-3xl text-center">
      <h3 class="text-3xl font-bold mb-6">O mnie</h3>
      <p class="text-gray-700 text-lg">Cześć! Nazywam się Marek i prowadzę ten blog, aby dzielić się z Wami ciekawostkami ze świata oraz przemyśleniami na temat sukcesu i finansowej wolności. Moim celem jest inspirowanie ludzi do rozwoju i odkrywania tego, co niezwykłe.</p>
    </div>
  </section>

  <!-- Kontakt -->
  <section id="contact" class="container mx-auto py-16 px-4 text-center">
    <h3 class="text-3xl font-bold mb-6">Kontakt</h3>
    <p class="text-gray-700 mb-6">Masz pytania lub chcesz nawiązać współpracę? Odezwij się do mnie przez Instagram:</p>
    <a href="https://www.instagram.com/mare66222?igsh=NGN2dWJpeHlpMWJ1" target="_blank" class="inline-block bg-indigo-600 text-white px-6 py-3 rounded-2xl shadow-md hover:bg-indigo-700 transition">Mój Instagram</a>
  </section>

  <!-- Stopka -->
  <footer class="bg-white shadow-inner py-6 mt-10">
    <div class="container mx-auto text-center text-gray-600">
      <p>&copy; 2025 Ciekawy Świat. Wszystkie prawa zastrzeżone.</p>
    </div>
  </footer>
</body>
</html>
