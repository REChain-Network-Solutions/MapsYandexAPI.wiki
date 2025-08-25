<html>
<body>
<!--StartFragment--><html><head></head><body><p>Here's a polished, wiki-style documentation entry for the <strong>MapsYandexAPI</strong> repository by <strong>REChain-Network-Solutions</strong>:</p>
<hr>
<h2>MapsYandexAPI (Репозиторий)</h2>
<p><strong>Описание</strong><br>
<em>MapsYandexAPI</em> — демонстрационный проект, иллюстрирующий основные возможности API Яндекс Карт (MapKit) для внедрения интерактивных карт на веб-страницах (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>).</p>
<hr>
<h3>Основные возможности</h3>
<ul>
<li>
<p>Инициализация карты с заданными настройками (центр, зум, контролы)</p>
</li>
<li>
<p>Добавление <strong>маркеров</strong> (Placemark)</p>
</li>
<li>
<p>Создание <strong>полигонов</strong> (Polygon)</p>
</li>
<li>
<p>Рисование <strong>линий</strong> (Polyline)</p>
</li>
<li>
<p>Управление <strong>зумом</strong> и <strong>центром карты</strong></p>
</li>
<li>
<p>Обработка <strong>событий карты</strong> (например, клики)</p>
</li>
<li>
<p><strong>Геокодирование</strong> адресов</p>
</li>
<li>
<p><strong>Расчёт расстояний</strong> между точками</p>
</li>
<li>
<p>Добавление маркеров по клику<br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
<hr>
<h3>Дополнительные функции</h3>
<ul>
<li>
<p>Автоматическое использование <strong>случайных цветов</strong> для объектов</p>
</li>
<li>
<p><strong>Адаптивный дизайн</strong> для разных устройств</p>
</li>
<li>
<p><strong>Автоматическое обновление информации</strong> (напр. при добавлении объектов)</p>
</li>
<li>
<p><strong>Счетчик объектов</strong> на карте</p>
</li>
<li>
<p><strong>Информационная панель</strong> (dashboard)<br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
<hr>
<h3>Установка и запуск</h3>
<p><strong>Требования:</strong></p>
<ul>
<li>
<p>Веб-браузер с поддержкой ES6+ JavaScript</p>
</li>
<li>
<p>API-ключ Яндекс Карт</p>
</li>
<li>
<p><strong>Локальный веб-сервер</strong> (желательно, чтобы избежать CORS-проблем)<br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
<p><strong>Инструкции:</strong></p>
<ol>
<li>
<p>Получите API-ключ Яндекс Карт, зарегистрировав приложение на платформе разработчика Яндекса (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p>В файле <code inline="">index.html</code> вставьте ваш API ключ:</p>
<pre><code class="language-html">&lt;script src="https://api-maps.yandex.ru/2.1/?apikey=ВАШ_API_КЛЮЧ&amp;lang=ru_RU"&gt;&lt;/script&gt;
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p>Для локального запуска:</p>
<ul>
<li>
<p>Python: <code inline="">python -m http.server 8000</code></p>
</li>
<li>
<p>Node.js: <code inline="">npx http-server</code></p>
</li>
<li>
<p>PHP: <code inline="">php -S localhost:8000</code><br>
Или просто открыть <code inline="">index.html</code> (работает не на всех функциях) (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
</li>
<li>
<p>Перейдите в браузере на <code inline="">http://localhost:8000</code> (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ol>
<hr>
<h3>Использование функциональности</h3>
<ul>
<li>
<p><strong>Добавление маркера</strong>: нажмите кнопку «Add Marker» или вызовите <code inline="">window.mapKit.addRandomMarker()</code> (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p><strong>Добавление полигона/линии</strong> аналогичными методами (<code inline="">addRandomPolygon</code>, <code inline="">addRandomPolyline</code>) (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p><strong>Очистка всех объектов</strong>: <code inline="">window.mapKit.clearAll()</code> (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p><strong>Поиск по адресу</strong>:</p>
<pre><code class="language-js">const coords = await window.mapKit.searchByAddress('Москва, Красная площадь');
``` :contentReference[oaicite:11]{index=11}  
</code></pre>
</li>
<li>
<p><strong>Расчёт расстояния</strong>:</p>
<pre><code class="language-js">const point1 = [55.7558, 37.6176]; // Москва
const point2 = [59.9311, 30.3609]; // Санкт-Петербург
const distance = window.mapKit.calculateDistance(point1, point2);
console.log(`Расстояние: ${distance} метров`);
``` :contentReference[oaicite:12]{index=12}  
</code></pre>
</li>
<li>
<p><strong>Получение текущего центра карты</strong>: <code inline="">window.mapKit.getCenter()</code> (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p><strong>Установка зума</strong>:</p>
<pre><code class="language-js">window.mapKit.map.setZoom(15);
``` :contentReference[oaicite:14]{index=14}
</code></pre>
</li>
</ul>
<hr>
<h3>Архитектура</h3>
<p>Реализован главный класс <code inline="">YandexMapKit</code> с такими полями:</p>
<ul>
<li>
<p><code inline="">map</code>: экземпляр карты</p>
</li>
<li>
<p><code inline="">objects</code>, <code inline="">markers</code>, <code inline="">polygons</code>, <code inline="">polylines</code>: массивы объектов на карте</p>
</li>
<li>
<p><code inline="">isInitialized</code>: статус инициализации карты<br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
<p>Структура проекта:</p>
<pre><code>index.html      — HTML-страница
styles.css      — стили
mapkit.js       — основной JS-код (API обёртка)
README.md       — документация
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<hr>
<h3>Кастомизация</h3>
<p><strong>Маркеры</strong> (<code inline="">ymaps.Placemark</code>):</p>
<pre><code class="language-js">const marker = new ymaps.Placemark(coords, {
  balloonContent: 'Текст в балуне'
}, {
  preset: 'islands#blueDotIcon',
  iconColor: '#ff0000'
});
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<p><strong>Полигоны</strong>:</p>
<pre><code class="language-js">const polygon = new ymaps.Polygon([points], {
  balloonContent: 'Описание полигона'
}, {
  fillColor: '#ff0000',
  strokeColor: '#000000',
  strokeWidth: 2,
  fillOpacity: 0.6
});
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<p><strong>Линии</strong>:</p>
<pre><code class="language-js">const polyline = new ymaps.Polyline([points], {
  balloonContent: 'Описание линии'
}, {
  strokeColor: '#ff0000',
  strokeWidth: 3
});
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<p><strong>Настройки карты</strong>:</p>
<pre><code class="language-js">this.map = new ymaps.Map('map', {
  center: [55.7558, 37.6176],
  zoom: 10,
  controls: ['zoomControl', 'fullscreenControl', 'geolocationControl']
});
</code></pre>
<p>(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<hr>
<h3>Отладка и рекомендации</h3>
<ul>
<li>
<p>Проверьте консоль браузера (Dev Tools) — должны выводиться логи вроде “Инициализация Яндекс Карт…” и “Добавлен маркер…” (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p>Убедитесь, что карта загружена: <code inline="">console.log(typeof ymaps)</code> должно вывести <code inline="">"function"</code> (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
<li>
<p>Проблемы с отображением:</p>
<ul>
<li>
<p>Проверьте API-ключ</p>
</li>
<li>
<p>Используйте локальный сервер вместо прямого открытия файла</p>
</li>
<li>
<p>Следите за значением <code inline="">isInitialized</code><br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h3>Вклад в проект</h3>
<ol>
<li>
<p>Форкните репозиторий</p>
</li>
<li>
<p>Создайте feature-ветку (<code inline="">git checkout -b feature/...</code>)</p>
</li>
<li>
<p>Сделайте коммит с изменениями</p>
</li>
<li>
<p>Отправьте ветку и откройте Pull Request<br>
(<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
</li>
</ol>
<p>При любых ошибках или предложениях: используйте систему <strong>Issues</strong> на GitHub (<a href="https://github.com/REChain-Network-Solutions/MapsYandexAPI.git" title="GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление">GitHub</a>)</p>
<hr>
<h2>Краткий обзор</h2>

Элемент | Детали
-- | --
Назначение | Демонстрационная обёртка для API Яндекс Карт
Основной язык | Kotlin (94.6 %), JavaScript, HTML, CSS
Лицензия | BSD-3-Clause License
Статистика | ★ 1, 0 forks, 0 issues
Последняя активность | Последнее обновление: декабрь 2024 года (GitHub)


<hr>
<p>Хочешь, могу помочь написать более развернутое техническое руководство по каждому модулю, добавить примеры или перевести документ на другой язык — скажи, что нужно!</p></body></html><!--EndFragment-->
</body>
</html>Here's a polished, wiki-style documentation entry for the **MapsYandexAPI** repository by **REChain-Network-Solutions**:

---

## MapsYandexAPI (Репозиторий)

**Описание**
*MapsYandexAPI* — демонстрационный проект, иллюстрирующий основные возможности API Яндекс Карт (MapKit) для внедрения интерактивных карт на веб-страницах ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1]).

---

### Основные возможности

* Инициализация карты с заданными настройками (центр, зум, контролы)
* Добавление **маркеров** (Placemark)
* Создание **полигонов** (Polygon)
* Рисование **линий** (Polyline)
* Управление **зумом** и **центром карты**
* Обработка **событий карты** (например, клики)
* **Геокодирование** адресов
* **Расчёт расстояний** между точками
* Добавление маркеров по клику
  ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Дополнительные функции

* Автоматическое использование **случайных цветов** для объектов
* **Адаптивный дизайн** для разных устройств
* **Автоматическое обновление информации** (напр. при добавлении объектов)
* **Счетчик объектов** на карте
* **Информационная панель** (dashboard)
  ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Установка и запуск

**Требования:**

* Веб-браузер с поддержкой ES6+ JavaScript
* API-ключ Яндекс Карт
* **Локальный веб-сервер** (желательно, чтобы избежать CORS-проблем)
  ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

**Инструкции:**

1. Получите API-ключ Яндекс Карт, зарегистрировав приложение на платформе разработчика Яндекса ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
2. В файле `index.html` вставьте ваш API ключ:

   ```html
   <script src="https://api-maps.yandex.ru/2.1/?apikey=ВАШ_API_КЛЮЧ&lang=ru_RU"></script>
   ```

   ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
3. Для локального запуска:

   * Python: `python -m http.server 8000`
   * Node.js: `npx http-server`
   * PHP: `php -S localhost:8000`
     Или просто открыть `index.html` (работает не на всех функциях) ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
4. Перейдите в браузере на `http://localhost:8000` ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Использование функциональности

* **Добавление маркера**: нажмите кнопку «Add Marker» или вызовите `window.mapKit.addRandomMarker()` ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* **Добавление полигона/линии** аналогичными методами (`addRandomPolygon`, `addRandomPolyline`) ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* **Очистка всех объектов**: `window.mapKit.clearAll()` ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* **Поиск по адресу**:

  ````js
  const coords = await window.mapKit.searchByAddress('Москва, Красная площадь');
  ``` :contentReference[oaicite:11]{index=11}  
  ````
* **Расчёт расстояния**:

  ````js
  const point1 = [55.7558, 37.6176]; // Москва
  const point2 = [59.9311, 30.3609]; // Санкт-Петербург
  const distance = window.mapKit.calculateDistance(point1, point2);
  console.log(`Расстояние: ${distance} метров`);
  ``` :contentReference[oaicite:12]{index=12}  
  ````
* **Получение текущего центра карты**: `window.mapKit.getCenter()` ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* **Установка зума**:

  ````js
  window.mapKit.map.setZoom(15);
  ``` :contentReference[oaicite:14]{index=14}
  ````

---

### Архитектура

Реализован главный класс `YandexMapKit` с такими полями:

* `map`: экземпляр карты
* `objects`, `markers`, `polygons`, `polylines`: массивы объектов на карте
* `isInitialized`: статус инициализации карты
  ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

Структура проекта:

```
index.html      — HTML-страница
styles.css      — стили
mapkit.js       — основной JS-код (API обёртка)
README.md       — документация
```

([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Кастомизация

**Маркеры** (`ymaps.Placemark`):

```js
const marker = new ymaps.Placemark(coords, {
  balloonContent: 'Текст в балуне'
}, {
  preset: 'islands#blueDotIcon',
  iconColor: '#ff0000'
});
```

([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

**Полигоны**:

```js
const polygon = new ymaps.Polygon([points], {
  balloonContent: 'Описание полигона'
}, {
  fillColor: '#ff0000',
  strokeColor: '#000000',
  strokeWidth: 2,
  fillOpacity: 0.6
});
```

([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

**Линии**:

```js
const polyline = new ymaps.Polyline([points], {
  balloonContent: 'Описание линии'
}, {
  strokeColor: '#ff0000',
  strokeWidth: 3
});
```

([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

**Настройки карты**:

```js
this.map = new ymaps.Map('map', {
  center: [55.7558, 37.6176],
  zoom: 10,
  controls: ['zoomControl', 'fullscreenControl', 'geolocationControl']
});
```

([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Отладка и рекомендации

* Проверьте консоль браузера (Dev Tools) — должны выводиться логи вроде “Инициализация Яндекс Карт…” и “Добавлен маркер…” ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* Убедитесь, что карта загружена: `console.log(typeof ymaps)` должно вывести `"function"` ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])
* Проблемы с отображением:

  * Проверьте API-ключ
  * Используйте локальный сервер вместо прямого открытия файла
  * Следите за значением `isInitialized`
    ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

---

### Вклад в проект

1. Форкните репозиторий
2. Создайте feature-ветку (`git checkout -b feature/...`)
3. Сделайте коммит с изменениями
4. Отправьте ветку и откройте Pull Request
   ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1])

При любых ошибках или предложениях: используйте систему **Issues** на [GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git) ([GitHub][1])

---

## Краткий обзор

| Элемент              | Детали                                                |
| -------------------- | ----------------------------------------------------- |
| Назначение           | Демонстрационная обёртка для API Яндекс Карт          |
| Основной язык        | Kotlin (94.6 %), JavaScript, HTML, CSS                |
| Лицензия             | BSD-3-Clause License                                  |
| Статистика           | ★ 1, 0 forks, 0 issues                                |
| Последняя активность | Последнее обновление: декабрь 2024 года ([[GitHub](https://github.com/REChain-Network-Solutions/MapsYandexAPI.git)][1]) |

[1]: https://github.com/REChain-Network-Solutions/MapsYandexAPI.git "GitHub - REChain-Network-Solutions/MapsYandexAPI: # Яндекс Карты - Базовый API  Этот проект демонстрирует базовые функции работы с API Яндекс Карт (MapKit) для создания интерактивных карт на веб-страницах.  ##  Возможности  ### Основные функции: - ✅ Инициализация карты с настройками - ✅ Добавление маркеров (Placemark) - ✅ Создание полигонов (Polygon) - ✅ Рисование линий (Polyline) - ✅ Управление"