<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Memory Game</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            color: #333;
        }
        
        .container {
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            width: 90%;
            max-width: 800px;
            padding: 30px;
            margin-top: 20px;
            text-align: center;
        }
        
        header {
            text-align: center;
            margin-bottom: 25px;
        }
        
        h1 {
            color: #2575fc;
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        
        .instructions {
            color: #666;
            font-size: 1.1rem;
            margin-bottom: 20px;
            line-height: 1.5;
        }
        
        .score-board {
            display: flex;
            justify-content: space-around;
            margin-bottom: 20px;
            padding: 15px;
            background-color: #f8f9fa;
            border-radius: 10px;
            font-weight: bold;
            font-size: 1.2rem;
        }
        
        .game-board {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
            margin-bottom: 25px;
        }
        
        .card {
            height: 100px;
            perspective: 1000px;
            cursor: pointer;
        }
        
        .card-inner {
            position: relative;
            width: 100%;
            height: 100%;
            text-align: center;
            transition: transform 0.6s;
            transform-style: preserve-3d;
        }
        
        .card.flipped .card-inner {
            transform: rotateY(180deg);
        }
        
        .card-front, .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 8px;
            font-size: 1.2rem;
            font-weight: bold;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
        }
        
        .card-front {
            background: linear-gradient(135deg, #3a7bd5, #00d2ff);
            color: white;
        }
        
        .card-back {
            background-color: white;
            color: #333;
            transform: rotateY(180deg);
            padding: 10px;
        }
        
        .card.matched .card-back {
            background-color: #e8f5e9;
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }
        
        button {
            padding: 15px 30px;
            background-color: #3b5bdb;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1.1rem;
            font-weight: bold;
            transition: all 0.3s;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }
        
        button:hover {
            background-color: #364fc7;
            transform: translateY(-2px);
            box-shadow: 0 6px 8px rgba(0, 0, 0, 0.15);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        .results {
            text-align: center;
            padding: 30px;
        }
        
        .results h2 {
            margin-bottom: 20px;
            color: #3b5bdb;
        }
        
        .progress-bar {
            height: 12px;
            background-color: #e9ecef;
            border-radius: 6px;
            margin-bottom: 20px;
            overflow: hidden;
        }
        
        .progress {
            height: 100%;
            background: linear-gradient(90deg, #4dabf7, #3b5bdb);
            transition: width 0.3s ease;
        }
        
        .feedback {
            text-align: center;
            margin: 15px 0;
            font-weight: bold;
            min-height: 24px;
            font-size: 1.2rem;
        }
        
        .success {
            color: #40c057;
        }
        
        .error {
            color: #fa5252;
        }
        
        .match-animation {
            position: fixed;
            pointer-events: none;
            font-size: 2rem;
            font-weight: bold;
            color: #20c997;
            animation: floatUp 1s ease-in-out;
            z-index: 100;
        }
        
        @keyframes floatUp {
            0% {
                opacity: 1;
                transform: translateY(0);
            }
            100% {
                opacity: 0;
                transform: translateY(-100px);
            }
        }
        
        @media (max-width: 600px) {
            .game-board {
                grid-template-columns: repeat(3, 1fr);
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .card {
                height: 80px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>Vocabulary Memory Game</h1>
            <p class="instructions">Match each English word with its German translation. Flip two cards at a time to find matching pairs!</p>
        </header>
        
        <div class="score-board">
            <div>Moves: <span id="moves">0</span></div>
            <div>Matches: <span id="matches">0</span>/<span id="total">9</span></div>
            <div>Time: <span id="timer">0</span>s</div>
        </div>
        
        <div class="progress-bar">
            <div class="progress" id="progress"></div>
        </div>
        
        <div class="feedback" id="feedback">Find all matching pairs to win!</div>
        
        <div class="game-board" id="game-board">
            <!-- Cards will be generated here -->
        </div>
        
        <div class="controls">
            <button id="reset">New Game</button>
            <button id="hint">Give Hint</button>
        </div>
    </div>

    <script>
        // Vocabulary pairs (English to German)
        const vocabulary = [
            { english: "loud", german: "laut" },
            { english: "quiet", german: "ruhig" },
            { english: "impossible", german: "unmöglich" },
            { english: "harbour", german: "Hafen" },
            { english: "volcanic eruption", german: "Vulkanausbruch" },
            { english: "volcano", german: "Vulkan" },
            { english: "natural disaster", german: "Naturkatastrophe" },
            { english: "drought", german: "Dürre" },
            { english: "flood", german: "Flut" }
        ];

        // Game state
        let cards = [];
        let flippedCards = [];
        let matchedPairs = 0;
        let moves = 0;
        let startTime = null;
        let timerInterval = null;
        let gameActive = false;
        
        // DOM elements
        const gameBoard = document.getElementById('game-board');
        const movesElement = document.getElementById('moves');
        const matchesElement = document.getElementById('matches');
        const totalElement = document.getElementById('total');
        const timerElement = document.getElementById('timer');
        const progressElement = document.getElementById('progress');
        const feedbackElement = document.getElementById('feedback');
        const resetButton = document.getElementById('reset');
        const hintButton = document.getElementById('hint');
        
        // Initialize game
        totalElement.textContent = vocabulary.length;
        
        function initializeGame() {
            // Clear previous game state
            gameBoard.innerHTML = '';
            flippedCards = [];
            matchedPairs = 0;
            moves = 0;
            clearInterval(timerInterval);
            
            // Update UI
            movesElement.textContent = moves;
            matchesElement.textContent = matchedPairs;
            timerElement.textContent = '0';
            progressElement.style.width = '0%';
            feedbackElement.textContent = 'Find all matching pairs to win!';
            feedbackElement.className = 'feedback';
            
            // Create cards array with both English and German terms
            cards = [];
            vocabulary.forEach(pair => {
                cards.push({ content: pair.english, type: 'english', pair: pair.german });
                cards.push({ content: pair.german, type: 'german', pair: pair.english });
            });
            
            // Shuffle cards
            cards = shuffleArray(cards);
            
            // Create card elements
            cards.forEach((card, index) => {
                const cardElement = document.createElement('div');
                cardElement.className = 'card';
                cardElement.dataset.index = index;
                
                const cardInner = document.createElement('div');
                cardInner.className = 'card-inner';
                
                const cardFront = document.createElement('div');
                cardFront.className = 'card-front';
                cardFront.textContent = '?';
                
                const cardBack = document.createElement('div');
                cardBack.className = 'card-back';
                cardBack.textContent = card.content;
                
                cardInner.appendChild(cardFront);
                cardInner.appendChild(cardBack);
                cardElement.appendChild(cardInner);
                
                cardElement.addEventListener('click', () => flipCard(cardElement, index));
                gameBoard.appendChild(cardElement);
            });
            
            // Start timer
            startTime = Date.now();
            gameActive = true;
            timerInterval = setInterval(updateTimer, 1000);
        }
        
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }
        
        function flipCard(cardElement, index) {
            // Don't allow flipping if already flipped, matched, or two cards are already flipped
            if (!gameActive || cardElement.classList.contains('flipped') || 
                cardElement.classList.contains('matched') || flippedCards.length >= 2) {
                return;
            }
            
            // Flip the card
            cardElement.classList.add('flipped');
            flippedCards.push({ element: cardElement, index });
            
            // Check for match if two cards are flipped
            if (flippedCards.length === 2) {
                moves++;
                movesElement.textContent = moves;
                
                const card1 = cards[flippedCards[0].index];
                const card2 = cards[flippedCards[1].index];
                
                // Check if cards match
                if ((card1.type === 'english' && card2.type === 'german' && card1.pair === card2.content) ||
                    (card1.type === 'german' && card2.type === 'english' && card1.pair === card2.content)) {
                    // Match found
                    setTimeout(() => {
                        flippedCards[0].element.classList.add('matched');
                        flippedCards[1].element.classList.add('matched');
                        
                        flippedCards = [];
                        matchedPairs++;
                        matchesElement.textContent = matchedPairs;
                        
                        // Update progress
                        progressElement.style.width = `${(matchedPairs / vocabulary.length) * 100}%`;
                        
                        // Show match animation
                        showMatchAnimation('Match found!');
                        
                        // Check for game completion
                        if (matchedPairs === vocabulary.length) {
                            endGame();
                        }
                    }, 500);
                } else {
                    // No match
                    setTimeout(() => {
                        flippedCards[0].element.classList.remove('flipped');
                        flippedCards[1].element.classList.remove('flipped');
                        flippedCards = [];
                    }, 1000);
                }
            }
        }
        
        function updateTimer() {
            if (gameActive) {
                const elapsedTime = Math.floor((Date.now() - startTime) / 1000);
                timerElement.textContent = elapsedTime;
            }
        }
        
        function endGame() {
            clearInterval(timerInterval);
            gameActive = false;
            
            const elapsedTime = Math.floor((Date.now() - startTime) / 1000);
            feedbackElement.textContent = `Congratulations! You found all matches in ${moves} moves and ${elapsedTime} seconds!`;
            feedbackElement.className = 'feedback success';
        }
        
        function showMatchAnimation(text) {
            const animation = document.createElement('div');
            animation.className = 'match-animation';
            animation.textContent = text;
            animation.style.left = `${window.innerWidth / 2 - 100}px`;
            animation.style.top = `${window.innerHeight / 2}px`;
            
            document.body.appendChild(animation);
            
            setTimeout(() => {
                document.body.removeChild(animation);
            }, 1000);
        }
        
        function giveHint() {
            if (!gameActive || matchedPairs === vocabulary.length) return;
            
            // Find unmatched cards
            const unmatchedCards = [];
            const cardElements = document.querySelectorAll('.card');
            
            cardElements.forEach((cardElement, index) => {
                if (!cardElement.classList.contains('matched') && !cardElement.classList.contains('flipped')) {
                    unmatchedCards.push({ element: cardElement, index });
                }
            });
            
            if (unmatchedCards.length < 2) return;
            
            // Find a matching pair among unmatched cards
            let matchFound = false;
            for (let i = 0; i < unmatchedCards.length - 1 && !matchFound; i++) {
                for (let j = i + 1; j < unmatchedCards.length && !matchFound; j++) {
                    const card1 = cards[unmatchedCards[i].index];
                    const card2 = cards[unmatchedCards[j].index];
                    
                    if ((card1.type === 'english' && card2.type === 'german' && card1.pair === card2.content) ||
                        (card1.type === 'german' && card2.type === 'english' && card1.pair === card2.content)) {
                        // Highlight the matching pair
                        unmatchedCards[i].element.classList.add('flipped');
                        unmatchedCards[j].element.classList.add('flipped');
                        
                        setTimeout(() => {
                            unmatchedCards[i].element.classList.remove('flipped');
                            unmatchedCards[j].element.classList.remove('flipped');
                        }, 2000);
                        
                        matchFound = true;
                        feedbackElement.textContent = 'Hint: A matching pair is highlighted!';
                        feedbackElement.className = 'feedback success';
                    }
                }
            }
        }
        
        // Event listeners
        resetButton.addEventListener('click', initializeGame);
        hintButton.addEventListener('click', giveHint);
        
        // Start the game
        initializeGame();
    </script>
</body>
</html>
