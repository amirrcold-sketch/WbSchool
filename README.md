# WbSchool
const fetch = require("node-fetch");

exports.handler = async (event) => {
  try {
    const { name, phone } = JSON.parse(event.body);

    const token = process.env.TELEGRAM_BOT_TOKEN;   // укажешь в Netlify
    const chatId = process.env.TELEGRAM_CHAT_ID;    // тоже в Netlify
    const text = `Новая заявка:%0AИмя: ${name}%0AТелефон: ${phone}`;

    const url = `https://api.telegram.org/bot${token}/sendMessage?chat_id=${chatId}&text=${text}`;

    const res = await fetch(url);
    if (!res.ok) throw new Error("Ошибка Telegram API");

    return { statusCode: 200, body: "ok" };
  } catch (err) {
    return { statusCode: 500, body: err.message };
  }
};
document.getElementById("contactForm").addEventListener("submit", async function(e){
  e.preventDefault();

  let name = document.getElementById("name").value;
  let phone = document.getElementById("phone").value;

  const response = await fetch("/.netlify/functions/sendTelegram", {
    method: "POST",
    body: JSON.stringify({ name, phone })
  });

  if (response.ok) {
    alert("Заявка отправлена!");
    document.getElementById("contactForm").reset();
  } else {
    alert("Ошибка при отправке. Попробуйте позже.");
  }
});
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #fff;
  color: #333;
}

.hero {
  background: #6a0dad;
  color: white;
  padding: 60px 20px;
  text-align: center;
}

.hero h1 { font-size: 2.5em; margin: 0; }
.hero p { font-size: 1.2em; margin: 15px 0; }

.btn {
  background: #6a0dad;
  color: white;
  padding: 12px 24px;
  border-radius: 8px;
  text-decoration: none;
  display: inline-block;
  margin-top: 15px;
}

section {
  padding: 60px 20px;
  max-width: 900px;
  margin: auto;
}

h2 {
  color: #6a0dad;
  text-align: center;
}

ul {
  list-style: none;
  padding: 0;
}

ul li {
  margin: 10px 0;
  padding-left: 20px;
  position: relative;
}

ul li::before {
  content: "✔";
  color: #6a0dad;
  position: absolute;
  left: 0;
}

.tariffs {
  display: grid;
  gap: 20px;
  grid-template-columns: 1fr 1fr;
}

.tariff {
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 20px;
  background: #f9f9f9;
  text-align: center;
}

.tariff.wide { grid-column: span 2; }

.price-old {
  text-decoration: line-through;
  color: #999;
}

.price-new {
  font-size: 1.5em;
  color: #6a0dad;
}

form {
  display: flex;
  flex-direction: column;
  max-width: 400px;
  margin: auto;
}

form input {
  margin: 10px 0;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
}

footer {
  background: #f0f0f0;
  padding: 20px;
  text-align: center;
}
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Курс ProstoWb</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

<header class="hero">
  <h1>Курс ProstoWb</h1>
  <p>Освой профессию продавца на Wildberries за месяц</p>
  <a href="#tariffs" class="btn">Записаться на курс</a>
</header>

<section>
  <h2>О курсе</h2>
  <p>Курс создан для новичков и действующих продавцов, которые хотят полностью освоить продажи на Wildberries. Практика, поддержка и гарантированный результат.</p>
</section>

<section>
  <h2>Программа курса</h2>
  <ul>
    <li>Регистрация и настройка кабинета продавца</li>
    <li>Выбор товара и анализ спроса</li>
    <li>Работа с карточкой товара</li>
    <li>Продвижение и реклама</li>
    <li>Аналитика и масштабирование</li>
  </ul>
</section>

<section>
  <h2>Преимущества</h2>
  <ul>
    <li>Сертификат от нашей школы</li>
    <li>Возврат денег при отсутствии результата</li>
    <li>Поддержка куратора в течение 3 месяцев</li>
  </ul>
</section>

<section id="tariffs">
  <h2>Тарифы</h2>
  <div class="tariffs">
    <div class="tariff">
      <h3>Онлайн</h3>
      <p class="price-old">50 000 ₽</p>
      <p class="price-new">30 000 ₽</p>
      <a href="https://example.com/pay-online" class="btn">Оплатить</a>
    </div>
    <div class="tariff">
      <h3>Офлайн</h3>
      <p class="price-old">60 000 ₽</p>
      <p class="price-new">40 000 ₽</p>
      <a href="https://example.com/pay-offline" class="btn">Оплатить</a>
    </div>
    <div class="tariff wide">
      <h3>VIP-наставничество</h3>
      <p class="price-old">100 000 ₽</p>
      <p class="price-new">80 000 ₽</p>
      <a href="https://example.com/pay-vip" class="btn">Оплатить</a>
    </div>
  </div>
</section>

<section>
  <h2>Оставить заявку</h2>
  <form id="contactForm">
    <input type="text" id="name" placeholder="Ваше имя" required>
    <input type="tel" id="phone" placeholder="Телефон" required>
    <button type="submit" class="btn">Отправить</button>
  </form>
</section>

<footer>
  <p>© 2025 ProstoWb. Все права защищены.</p>
</footer>

<script src="script.js"></script>
</body>
</html>
