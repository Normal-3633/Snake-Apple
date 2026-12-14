# SnAckY V1.0

# 🐍 Exercices – Jeu Snake (SnAckY V1.0)

Découvrez SnAckY, une version captivante du classique jeu Snake qui vous plonge dans un monde de stratégie et de rapidité. Ce jeu simple mais addictif vous met au défi de guider un serpent à travers un plateau, en collectant de la nourriture pour grandir tout en évitant de vous heurter aux murs ou à votre propre corps. Avec des commandes intuitives et une mécanique de jeu facile à comprendre, SnAckY est accessible à tous, des débutants aux joueurs expérimentés. Choisissez votre vitesse et voyez si vous pouvez battre votre meilleur score ! Prêt à relever le défi ? Saisissez les commandes et montrez de quoi vous êtes capable !

```javascript

<html>
<head>
    <title>SnAckY V1.0</title>

    <style>
        /* ========== STYLES CSS ========== */
        input {
            border: 1px blue dashed;
            width: 50px;
            text-align: right;
        }
        button {
            border: 1px blue solid;
            width: 80px;
            text-align: center;
        }
        body {
            font-family: Tahoma;
            font-size: 12px;
            margin: 0px;
        }
        td {
            font-family: Tahoma;
            font-size: 12px;
        }
        select {
            font-family: Tahoma;
            font-size: 12px;
        }
        #plateau {
            position: absolute;
            width: 372px;
            height: 225px;
            background: #C0C0C0;
        }
    </style>

    <script>
        // ========== VARIABLES GLOBALES ==========
        // Taille d'un élément du serpent (en pixels)
        const ELEMENT_WIDTH = 12;
        const ELEMENT_HEIGHT = 14;

        // Taille maximale du plateau de jeu (en pixels)
        const GAME_AREA_WIDTH = ELEMENT_WIDTH * 30;
        const GAME_AREA_HEIGHT = ELEMENT_HEIGHT * 15;

        // Position initiale du serpent
        let snake = [{ "x": ELEMENT_WIDTH * 10, "y": ELEMENT_HEIGHT * 10 }];

        // Directions possibles
        const LEFT = { "x": -ELEMENT_WIDTH, "y": 0 };
        const RIGHT = { "x": +ELEMENT_WIDTH, "y": 0 };
        const UP = { "x": 0, "y": -ELEMENT_HEIGHT };
        const DOWN = { "x": 0, "y": +ELEMENT_HEIGHT };

        // État du jeu
        let isGameOver = false;
        let isPaused = false;
        let canMove = true;
        let currentDirection = RIGHT;
        let snakeLength = 5;
        let gameSpeed = 50;
        let playerScore = 0;
        let foodPosition = {};

        // Timer pour le mouvement automatique
        let gameTimer;

        // ========== FONCTIONS ==========

        // Initialise le jeu
        function initGame() {
            isGameOver = false;
            isPaused = false;
            canMove = true;
            currentDirection = RIGHT;
            snakeLength = 5;
            gameSpeed = 50;
            playerScore = 0;
            snake = [{ "x": ELEMENT_WIDTH * 10, "y": ELEMENT_HEIGHT * 10 }];
            document.getElementById("infoScore").value = "0";
            placeFood();
            renderGame();
            moveSnake();
        }

        // Place la nourriture aléatoirement (hors du serpent)
        function placeFood() {
            let isValidPosition = false;
            while (!isValidPosition) {
                isValidPosition = true;
                foodPosition = {
                    "x": parseInt(Math.random() * 30) * ELEMENT_WIDTH,
                    "y": parseInt(Math.random() * 15) * ELEMENT_HEIGHT
                };
                for (let i = 0; i < snake.length; i++) {
                    if (foodPosition.x === snake[i].x && foodPosition.y === snake[i].y) {
                        isValidPosition = false;
                    }
                }
            }
        }

        // Déplace et fait grandir le serpent
        function growSnake(snakeArray, direction, maxLength) {
            // Calcule la nouvelle position de la tête
            let newHeadX = snakeArray[snakeArray.length - 1].x + direction.x;
            let newHeadY = snakeArray[snakeArray.length - 1].y + direction.y;

            // Gestion des bords : si le serpent sort, il réapparaît de l'autre côté
            newHeadX = (newHeadX > GAME_AREA_WIDTH) ? 0 : ((newHeadX < 0) ? GAME_AREA_WIDTH : newHeadX);
            newHeadY = (newHeadY > GAME_AREA_HEIGHT) ? 0 : ((newHeadY < 0) ? GAME_AREA_HEIGHT : newHeadY);

            // Ajoute la nouvelle tête
            snakeArray.push({ "x": newHeadX, "y": newHeadY });

            // Si le serpent est trop long, on supprime la queue
            if (snakeArray.length > maxLength) {
                snakeArray.splice(0, 1);
            }

            // Vérifie si le serpent se mord lui-même
            let isCollision = false;
            for (let i = 0; i < snakeArray.length - 1; i++) {
                if (newHeadX === snakeArray[i].x && newHeadY === snakeArray[i].y) {
                    isCollision = true;
                }
            }
            return isCollision;
        }

        // Boucle de déplacement du serpent
        function moveSnake() {
            isGameOver = growSnake(snake, currentDirection, snakeLength);
            canMove = true;

            // Vérifie si le serpent a mangé la nourriture
            if (Math.abs(snake[snake.length - 1].x - foodPosition.x) < ELEMENT_WIDTH &&
                Math.abs(snake[snake.length - 1].y - foodPosition.y) < ELEMENT_HEIGHT) {
                snakeLength += 5;
                playerScore += 100;
                placeFood();
                document.getElementById("infoScore").value = playerScore;
            }

            // Met à jour l'affichage
            renderGame();

            // Gestion de la boucle de jeu
            if (!isPaused) {
                if (!isGameOver) {
                    gameTimer = setTimeout(moveSnake, 101 - gameSpeed);
                } else {
                    alert("Perdu !");
                }
            }
        }

        // Affiche le serpent et la nourriture
        function renderGame() {
            let gameHTML = "";

            // Dessine le serpent
            for (let i = 0; i < snake.length; i++) {
                gameHTML += `<div style='position:absolute;left:${snake[i].x}px;top:${snake[i].y}px;background:#000000;width:${ELEMENT_WIDTH}px;height:${ELEMENT_HEIGHT}px;color:#FFFFFF'>&nbsp;</div>`;
            }

            // Dessine la nourriture
            gameHTML += `<div style='position:absolute;left:${foodPosition.x}px;top:${foodPosition.y}px;background:#FFE0FF;width:${ELEMENT_WIDTH}px;height:${ELEMENT_HEIGHT}px;'></div>`;

            // Met à jour le plateau
            document.getElementById("plateau").innerHTML = gameHTML;
        }

        // Gère les touches du clavier pour les déplacements
        function handleKeyPress(event) {
            let keyCode = window.event ? event.keyCode : event.which;

            if (canMove && !isPaused) {
                switch (keyCode) {
                    case 37: // Flèche gauche
                        if (currentDirection !== RIGHT) {
                            canMove = false;
                            currentDirection = LEFT;
                        }
                        break;
                    case 38: // Flèche haut
                        if (currentDirection !== DOWN) {
                            canMove = false;
                            currentDirection = UP;
                        }
                        break;
                    case 39: // Flèche droite
                        if (currentDirection !== LEFT) {
                            canMove = false;
                            currentDirection = RIGHT;
                        }
                        break;
                    case 40: // Flèche bas
                        if (currentDirection !== UP) {
                            canMove = false;
                            currentDirection = DOWN;
                        }
                        break;
                }
            }
        }
    </script>
</head>

<body onload="initGame();" onkeydown="handleKeyPress(event)">
    <center>
        <br><br>
        <b>SnAckY V1.0</b>
        <br><br>
        <table cellpadding="0" cellspacing="0" style="width:372px;">
            <tr>
                <td style="text-align:center;">
                    Score&nbsp;<input type="text" value="0" id="infoScore">
                    <br><br>
                    <button onclick="if (!isGameOver) { isPaused = !isPaused; if (!isPaused) moveSnake(); this.innerHTML = (isPaused) ? '*Reprendre*' : 'Pause'; }">
                        Pause
                    </button>&nbsp;
                    <button onclick="isPaused = true; if (isGameOver || confirm('Recommencer ?')) { clearTimeout(gameTimer); initGame(); } else { isPaused = false; moveSnake(); }">
                        Start
                    </button>&nbsp;
                    Vitesse&nbsp;
                    <select onchange="gameSpeed = this.value; this.blur();">
                        <option value="100">La plus rapide</option>
                        <option value="75">Rapide</option>
                        <option value="50" selected>Normale</option>
                        <option value="25">Lente</option>
                        <option value="0">La plus lente</option>
                    </select>
                    <br><br>
                </td>
            </tr>
            <tr>
                <td>
                    <div id="plateau"></div>
                </td>
            </tr>
        </table>
    </center>
</body>
</html>

```


##### 🧪 Exercice 1 – Ajouter un compteur de longueurs du serpent 🟢

🎯 Objectif

Afficher la **longueur actuelle du serpent** en temps réel.

---

🧠 Pistes

- Une variable `snakeLength` existe déjà
- Mettre à jour un champ `<input>` ou `<span>` chaque fois que le serpent grandit
- Afficher la longueur dans la page HTML

---

🧩 Piste HTML

<div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary" id="bkmrk-longueur-%3A-%3Cinput-ty"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs">  
</div></div></div><div class="overflow-y-auto p-4" dir="ltr">`Longueur : <span class="hljs-tag"><<span class="hljs-name">input</span></span> <span class="hljs-attr">type</span>=<span class="hljs-string">"text"</span> <span class="hljs-attr">id</span>=<span class="hljs-string">"infoLength"</span> <span class="hljs-attr">value</span>=<span class="hljs-string">"5"</span> <span class="hljs-attr">readonly</span>>`</div></div>---

🧩 Piste JavaScript

<div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary" id="bkmrk-%2F%2F-piste-%3A-apr%C3%A8s-avo"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs">  
</div></div></div><div class="overflow-y-auto p-4" dir="ltr">`<span class="hljs-comment">// PISTE : après avoir fait grandir le serpent</span><span class="hljs-variable language_">document</span>.<span class="hljs-title function_">getElementById</span>(<span class="hljs-string">"infoLength"</span>).<span class="hljs-property">value</span> = snake.<span class="hljs-property">length</span>;`</div></div>💡 Astuce : Mettre cette ligne à la fin de `moveSnake()` ou `growSnake()`.

---

##### 🧪 Exercice 2 – Ajouter un « Mur » au lieu du rebond 🌐

🎯 Objectif

Faire en sorte que le serpent **meure lorsqu’il touche le bord** du plateau au lieu de réapparaître de l’autre côté.

---

🧠 Pistes

- Dans `growSnake()` on gère actuellement le rebond via :

<div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary" id="bkmrk-newheadx-%3D-%28newheadx"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9">  
</div><div class="overflow-y-auto p-4" dir="ltr">`newHeadX = (newHeadX > <span class="hljs-variable constant_">GAME_AREA_WIDTH</span>) ? <span class="hljs-number">0</span> : ((newHeadX < <span class="hljs-number">0</span>) ? <span class="hljs-variable constant_">GAME_AREA_WIDTH</span> : newHeadX);`</div><div class="overflow-y-auto p-4" dir="ltr">`newHeadY = (newHeadY > <span class="hljs-variable constant_">GAME_AREA_HEIGHT</span>) ? <span class="hljs-number">0</span> : ((newHeadY < <span class="hljs-number">0</span>) ? <span class="hljs-variable constant_">GAME_AREA_HEIGHT</span> : newHeadY);`</div></div>- Pour le mur :
    
    
    - si `newHeadX` ou `newHeadY` dépasse les limites → `isCollision = true`

---

🧩 Piste JavaScript

<div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary" id="bkmrk-if-%28newheadx-%3C-0-%7C%7C-"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs">  
</div></div></div><div class="overflow-y-auto p-4" dir="ltr">`<span class="hljs-keyword">if</span> (newHeadX < <span class="hljs-number">0</span> || newHeadX > <span class="hljs-variable constant_">GAME_AREA_WIDTH</span> || newHeadY < <span class="hljs-number">0</span> || newHeadY > <span class="hljs-variable constant_">GAME_AREA_HEIGHT</span>) {`</div><div class="overflow-y-auto p-4" dir="ltr">`    isCollision = <span class="hljs-literal">true</span>; <span class="hljs-comment">// le serpent touche le mur</span>`</div><div class="overflow-y-auto p-4" dir="ltr">`}`</div></div>💡 Astuce : enlever la réinitialisation de `newHeadX` et `newHeadY` à 0.

---

##### 🧪 Exercice 3 – Ajouter un « Bonus » qui rapporte plus de points 🍎

🎯 Objectif

Parfois, faire apparaître un **bonus spécial** qui donne plus de points ou rallonge le serpent de plus de 1 élément.

---

🧠 Pistes

- Créer une probabilité à chaque placement de nourriture
- Utiliser un `if (Math.random() < 0.1)` pour 10% de chance de créer un bonus
- Différencier la couleur pour le bonus
- Bonus : +50 points et +10 longueur

---

🧩 Piste JavaScript

```javascript
// Dans placeFood()
let isBonus = false;
if (Math.random() < 0.1) { // 10% chance
    isBonus = true;
}

// Ensuite pour l'affichage
gameHTML += `<div style='position:absolute;left:${foodPosition.x}px;top:${foodPosition.y}px;background:${isBonus ? "#FFD700" : "#FFE0FF"};width:${ELEMENT_WIDTH}px;height:${ELEMENT_HEIGHT}px;'></div>`;

// Quand le serpent mange
if (/* collision avec nourriture */) {
    snakeLength += isBonus ? 10 : 5;
    playerScore += isBonus ? 150 : 100;
}
```

💡 Astuce : faire attention à la variable `isBonus` et la réinitialiser à chaque placement de nourriture.

</body></html>