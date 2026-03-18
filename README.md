# DIscord-Girls-und-punzer-Jatkosota
GUP wallpapers discord with customisation


----------CODE---------

@import url('https://raw.githack.com/VaporousCreeper/BetterDiscord-ThemesAndPlugins/master/Themes/GGO_Kirito/core.css');

:root{
     --background: url('https://initiate.alphacoders.com/content_requests/1845770-final.png');
    --activetext-colour: white;
    --activetext-colour: grey;

    --primary1-colour: red;
    --primary2-colour: rgba(255,0,0,0.5);
    --primary3-colour: rgba(100,0,0,0.6);
    --primary4-colour: rgba(100,0,0,0.4);

    --secondary1-colour: rgba(78, 78, 78, 0.3);
    --secondary2-colour: rgba(100, 100, 100, 0.5);
    --secondary3-colour: rgba(0,0,0,0.6);
    --secondary4-colour: rgba(0,0,0,0.3);

    /* === ЦВЕТ ТЕКСТА В БОКОВОЙ ПАНЕЛИ === */
    --sidebar-text-color: #ffffff;
    --sidebar-muted-text-color: #a0a0a0;
    --sidebar-active-text-color: #ffffff;
    --sidebar-hover-text-color: #ffffff;

    /* === ПРОЗРАЧНОСТЬ ФОНОВОГО ИЗОБРАЖЕНИЯ === */
    --bg-opacity: 0.1;  /* 0.0 = невидимое, 1.0 = полностью непрозрачное */
}

/* Фоновое изображение через псевдоэлемент с прозрачностью */
[class*="app-"] > [class*="app"],
[class*="appMount"] {
    position: relative;
}

[class*="app-"] > [class*="app"]::before,
[class*="appMount"]::before {
    content: "";
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background-image: var(--background);
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    opacity: var(--bg-opacity);
    z-index: -1;
    pointer-events: none;
}

/* Текст боковой панели */
[class*="sidebar"] [class*="name"],
[class*="sidebar"] [class*="channel"],
[class*="sidebar"] [class*="link"] {
    color: var(--sidebar-text-color) !important;
}

[class*="sidebar"] [class*="muted"],
[class*="sidebar"] [class*="category"],
[class*="sidebar"] [class*="headerText"] {
    color: var(--sidebar-muted-text-color) !important;
}

[class*="sidebar"] [class*="selected"] [class*="name"],
[class*="sidebar"] [class*="selected"] [class*="link"] {
    color: var(--sidebar-active-text-color) !important;
}

[class*="sidebar"] [class*="link"]:hover [class*="name"],
[class*="sidebar"] [class*="channel"]:hover {
    color: var(--sidebar-hover-text-color) !important;
}

[class*="nameTag"] [class*="username"],
[class*="panelSubtext"] {
    color: var(--sidebar-text-color) !important;
}
