<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Info Byte Website</title>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Kalnia:wght@700&family=MuseoModerno:wght@400;700&family=Yeseva+One&display=swap" rel="stylesheet" />
    <style>
        body {
            margin: 0;
            padding: 0;
            background-color: #000;
            color: #fff;
            position: relative;
            min-height: 100vh;
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        .intro-screen {
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #000000;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 100;
            transition: opacity 1s ease-in-out;
        }

        .logo-image {
            width: 180px;
            height: auto;
        }

        @keyframes pulse {
            0% {
                transform: scale(0.5);
                opacity: 0;
            }
            50% {
                transform: scale(1.2);
                opacity: 1;
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        .fade-out {
            opacity: 0;
            pointer-events: none;
        }

        .main-content {
            opacity: 0;
            visibility: hidden;
            transition: opacity 1s ease-in-out, visibility 0s 1s;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
            z-index: 2;
        }

        .fade-in {
            opacity: 1;
            visibility: visible;
        }

        #background-video {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            object-fit: cover;
            z-index: -2;
            filter: brightness(0.5);
        }

        .header {
            width: 100%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 5%;
            box-sizing: border-box;
            border-top: 2px solid #fff;
            border-bottom: 2px solid #fff;
            background-color: #000;
            z-index: 3;
            flex-shrink: 0;
        }

        .header-left {
            display: flex;
            align-items: center;
            flex-shrink: 0;
        }

        .header-left img {
            width: 120px;
            height: 120px;
            object-fit: cover;
            margin-right: 36px;
        }

        .header-center {
            flex-grow: 1;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .header-top {
            display: flex;
            justify-content: space-between;
            width: 100%;
            font-family: 'Times New Roman', Times, serif;
            font-size: 1.2em;
            padding-bottom: 5px;
            border-bottom: 1px solid #fff;
        }

        .time,
        .date {
            white-space: nowrap;
        }

        .header-middle {
            text-align: center;
            padding: 5px 0;
            border-top: 1px solid #fff;
            border-bottom: 1px solid #fff;
            width: 100%;
        }

        .header-middle h1 {
            font-family: 'Kalnia', cursive;
            font-size: 6em;
            margin: 0;
            letter-spacing: 2px;
            line-height: 1;
        }

        .header-right-video {
            flex-shrink: 0;
            width: 120px;
            height: 120px;
            margin-left: 36px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .header-right-video video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .main-container {
            display: flex;
            flex-grow: 1;
            position: relative;
            z-index: 1;
            width: 100%;
            height: calc(100vh - 150px);
        }

        .sidebar {
            height: 100%;
            width: 300px;
            background-color: transparent;
            display: flex;
            flex-direction: column;
            padding: 20px;
            box-sizing: border-box;
            border-right: 2px solid #fff;
            font-family: 'MuseoModerno', sans-serif;
            flex-shrink: 0;
        }

        .sidebar h2,
        .sidebar h3 {
            font-weight: 400;
            color: #fff;
            text-align: center;
        }

        .sidebar-menu {
            list-style: none;
            padding: 0;
            margin: 0;
            flex-grow: 1;
        }

        .sidebar-menu a {
            padding: 15px 8px;
            text-decoration: none;
            font-size: 20px;
            color: #fff;
            display: flex;
            align-items: center;
            transition: 0.3s;
            border-radius: 5px;
        }

        .sidebar-menu a:hover {
            background-color: rgba(255, 255, 255, 0.1);
            box-shadow: 0 0 10px rgba(255, 255, 255, 0.8);
        }

        .menu-icon {
            width: 24px;
            height: 24px;
            margin-right: 15px;
            filter: invert(1);
        }

        .sidebar-profile {
            display: flex;
            align-items: center;
            padding: 20px 0;
            border-top: 1px solid #fff;
        }

        .sidebar-profile .profile-pic {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background-color: #ccc;
            margin-right: 10px;
            background-image: url('https://placehold.co/40x40/ccc/fff?text=P');
            background-size: cover;
        }

        .sidebar-profile .profile-details {
            display: flex;
            flex-direction: column;
            font-size: 14px;
        }

        .articles-section-wrapper {
            flex-grow: 1;
            background-color: #000;
            padding: 20px;
            overflow-y: auto;
            border-right: 2px solid #fff;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .articles-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            padding: 0;
            max-width: 1000px;
            width: 100%;
        }

        .article-card {
            background-color: transparent;
            border: 1px solid #fff;
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            border-radius: 5px;
            transition: none;
            box-shadow: none;
        }

        .article-card-header {
            display: flex;
            flex-direction: column;
            margin-bottom: 10px;
        }

        .article-card-header h3 {
            margin: 0;
            font-family: 'MuseoModerno', sans-serif;
            font-size: 1.2em;
            line-height: 1.2;
            font-weight: 700;
        }

        .article-card-content {
            display: flex;
            flex-grow: 1;
            gap: 15px;
            margin-bottom: 10px;
            align-items: flex-start;
        }

        .article-card-text {
            flex-grow: 1;
            flex-basis: 50%;
        }

        .article-card p {
            font-size: 0.9em;
            line-height: 1.5;
            color: #ccc;
            margin: 0;
        }

        .article-card-image {
            width: 150px;
            height: 100px;
            object-fit: cover;
            border-radius: 5px;
            flex-shrink: 0;
        }

        .article-actions {
            display: flex;
            justify-content: flex-start;
            gap: 20px;
            margin-top: auto;
            align-items: center;
        }

        .action-icon {
            width: 20px;
            height: 20px;
            cursor: pointer;
            transition: transform 0.2s ease-in-out;
            filter: invert(1);
        }

        .action-icon:hover {
            transform: scale(1.1);
        }

        .feed-section {
            width: 350px;
            background-color: transparent;
            flex-shrink: 0;
            padding: 20px;
            box-sizing: border-box;
            font-family: 'MuseoModerno', sans-serif;
            overflow-y: hidden;
        }

        .feed-section h2 {
            margin-top: 0;
            color: #fff;
            text-align: center;
            font-size: 2em;
            margin-bottom: 20px;
        }

        .feed-category {
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }

        .feed-category:last-child {
            border-bottom: none;
        }

        .feed-category h3 {
            font-size: 1.3em;
            color: #fff;
            margin-top: 0;
            margin-bottom: 10px;
        }

        .feed-category ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .feed-category li {
            font-size: 0.9em;
            color: #ccc;
            margin-bottom: 8px;
            position: relative;
            padding-left: 15px;
        }

        .feed-category li::before {
            content: "•";
            color: #fff;
            position: absolute;
            left: 0;
            top: 0;
        }
    </style>
</head>
<body>
    <!-- Intro Screen with Logo Animation -->
    <div id="intro-screen" class="intro-screen">
        <img src="C:\Users\jashw\OneDrive\Pictures\Screenshots\logo.png.png" alt="Logo" class="logo-image rounded-full" />
    </div>

    <!-- Main Website Content - hidden by default -->
    <main id="main-content" class="main-content">
        <video id="background-video" autoplay loop muted>
            <source src="C:\Users\jashw\Downloads\glitersgalaxy.mp4" type="video/mp4" />
            Your browser does not support the video tag.
        </video>

        <header class="header">
            <div class="header-left">
                <img
                    src="C:\Users\jashw\OneDrive\Pictures\Screenshots\logo.png.png"
                    alt="Logo"
                    style="width: 120px; height: 120px; object-fit: cover; margin-right: 36px"
                />
            </div>

            <div class="header-center">
                <div class="header-top">
                    <div class="time" id="current-time"></div>
                    <div class="date" id="current-date"></div>
                </div>
                <div class="header-middle">
                    <h1>INFO BYTE</h1>
                </div>
            </div>

            <div class="header-right-video">
                <video autoplay loop muted>
                    <source src="C:\Users\jashw\Downloads\globe.mp4" type="video/mp4" />
                    Your browser does not support the video tag.
                </video>
            </div>
        </header>

        <div class="main-container">
            <div class="sidebar">
                <br />
                <br />
                <br />

                <ul class="sidebar-menu">
                    <br />
                    <li>
                        <a href="#">
                            <img
                                src="C:\Users\jashw\.vscode\thewhitetigerdotin\homeicon.png"
                                alt="Home Icon"
                                class="menu-icon"
                            />
                            Home
                        </a>
                    </li>
                    <li>
                        <a href="#">
                            <img
                                src="C:\Users\jashw\.vscode\thewhitetigerdotin\searchicon.png"
                                alt="Search Icon"
                                class="menu-icon"
                            />
                            Search
                        </a>
                    </li>
                    <li>
                        <a href="#">
                            <img
                                src="C:\Users\jashw\.vscode\thewhitetigerdotin\bellicon.png"
                                alt="Notification Icon"
                                class="menu-icon"
                            />
                            Notification
                        </a>
                    </li>
                    <li>
                        <a href="#">
                            <img
                                src="C:\Users\jashw\.vscode\thewhitetigerdotin\bookmarkicon.png"
                                alt="Bookmark Icon"
                                class="menu-icon"
                            />
                            Bookmarks
                        </a>
                    </li>
                </ul>
                <div class="sidebar-profile">
                    <div id="profile-pic" class="profile-pic"></div>
                    <div class="profile-details">
                        <span id="profile-name">Jashwanth</span>
                        <span id="profile-handle">@jashwanth1621</span>
                    </div>
                </div>
            </div>

            <div class="articles-section-wrapper">
                <div class="articles-grid">
                    <!-- Articles will be dynamically loaded here -->
                </div>
            </div>

            <div class="feed-section">
                <h2>FEED</h2>
                <!-- Feed will be dynamically loaded here -->
            </div>
        </div>
    </main>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const introScreen = document.getElementById('intro-screen');
            const mainContent = document.getElementById('main-content');

            if (!introScreen || !mainContent) {
                console.error('Intro or main content element not found!');
                if (mainContent) {
                    mainContent.classList.add('fade-in');
                }
                return;
            }

            setTimeout(() => {
                introScreen.classList.add('fade-out');
                introScreen.addEventListener(
                    'transitionend',
                    () => {
                        introScreen.style.display = 'none';
                        mainContent.classList.add('fade-in');
                    },
                    { once: true }
                );
            }, 2000);

            function updateDateTime() {
                const now = new Date();
                let hours = now.getHours();
                let minutes = now.getMinutes();
                let seconds = now.getSeconds();
                const ampm = hours >= 12 ? 'PM' : 'AM';
                hours = hours % 12;
                hours = hours ? hours : 12;
                minutes = minutes < 10 ? '0' + minutes : minutes;
                seconds = seconds < 10 ? '0' + seconds : seconds;
                const timeString = `${hours}:${minutes}:${seconds} ${ampm}`;
                const options = { year: 'numeric', month: 'long', day: 'numeric' };
                const dateString = now.toLocaleDateString('en-US', options);

                const timeElement = document.getElementById('current-time');
                const dateElement = document.getElementById('current-date');

                if (timeElement) timeElement.textContent = timeString;
                if (dateElement) dateElement.textContent = dateString;
            }
            updateDateTime();
            setInterval(updateDateTime, 1000);

            // Fetch and load articles dynamically
            async function loadArticles() {
                // Placeholder URL; replace with your AI back-end API URL
                const response = await fetch('http://localhost:5000/api/articles');
                const articles = await response.json();
                const articlesGrid = document.querySelector('.articles-grid');
                articlesGrid.innerHTML = ''; // Clear current content

                articles.forEach((article) => {
                    const card = document.createElement('div');
                    card.className = 'article-card';
                    card.innerHTML = `
                        <div class="article-card-header">
                            <h3>${article.title}</h3>
                        </div>
                        <div class="article-card-content">
                            <div class="article-card-text">
                                <p>${article.summary}</p>
                            </div>
                            <img src="${article.image}" alt="${article.title}" class="article-card-image" />
                        </div>
                        <div class="article-actions">
                            <img src="${article.likeIcon}" alt="Like" class="action-icon" />
                            <img src="${article.bookmarkIcon}" alt="Bookmark" class="action-icon" />
                            <img src="${article.shareIcon}" alt="Share" class="action-icon" />
                        </div>
                    `;
                    articlesGrid.appendChild(card);
                });
            }

            // Fetch and load feed dynamically
            async function loadFeed() {
                // Placeholder URL; replace with your AI back-end API URL
                const response = await fetch('http://localhost:5000/api/feed');
                const feedCategories = await response.json();
                const feedSection = document.querySelector('.feed-section');
                feedSection.innerHTML = '<h2>FEED</h2>'; // Reset feed content with heading

                feedCategories.forEach((category) => {
                    const categoryDiv = document.createElement('div');
                    categoryDiv.className = 'feed-category';

                    const title = document.createElement('h3');
                    title.textContent = category.name;
                    categoryDiv.appendChild(title);

                    const ul = document.createElement('ul');
                    category.items.forEach((item) => {
                        const li = document.createElement('li');
                        li.textContent = item;
                        ul.appendChild(li);
                    });

                    categoryDiv.appendChild(ul);
                    feedSection.appendChild(categoryDiv);
                });
            }

            // Load articles and feed on page load
            loadArticles().catch(console.error);
            loadFeed().catch(console.error);
        });
    </script>
</body>
</html>
