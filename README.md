<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sorry Na Love</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
        }

        .container {
            text-align: center;
            background: white;
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
            max-width: 500px;
            width: 90%;
        }

        .message {
            font-size: 2rem;
            color: #333;
            margin-bottom: 30px;
            font-weight: bold;
        }

        .buttons {
            display: flex;
            gap: 20px;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 15px 30px;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .yes-btn {
            background: linear-gradient(45deg, #ff6b6b, #ff8e8e);
            color: white;
            transform-origin: center;
        }

        .yes-btn:hover {
            transform: scale(1.05);
        }

        .no-btn {
            background: #gray;
            color: white;
            background: linear-gradient(45deg, #74b9ff, #0984e3);
        }

        .no-btn:hover {
            background: linear-gradient(45deg, #a29bfe, #6c5ce7);
        }

        /* Celebration styles */
        .celebration {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1000;
        }

        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background: #ff6b6b;
            animation: confetti-fall 3s linear infinite;
        }

        @keyframes confetti-fall {
            0% {
                transform: translateY(-100vh) rotate(0deg);
                opacity: 1;
            }
            100% {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        .success-message {
            display: none;
            font-size: 2.5rem;
            color: #ff6b6b;
            margin-top: 20px;
            animation: bounce 1s ease infinite alternate;
        }

        @keyframes bounce {
            from { transform: translateY(0px); }
            to { transform: translateY(-10px); }
        }

        .hidden {
            display: none !important;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="message">Sorry na love bati na tayo</div>
        <div class="buttons" id="buttons">
            <button class="btn yes-btn" id="yesBtn">YES</button>
            <button class="btn no-btn" id="noBtn">NO</button>
        </div>
        <div class="success-message" id="successMessage">
            💕 YAY! I LOVE YOU! 💕
        </div>
    </div>
    
    <div class="celebration" id="celebration"></div>

    <script>
        let noClickCount = 0;
        const yesBtn = document.getElementById('yesBtn');
        const noBtn = document.getElementById('noBtn');
        const buttons = document.getElementById('buttons');
        const successMessage = document.getElementById('successMessage');
        const celebration = document.getElementById('celebration');

        // Handle NO button clicks
        noBtn.addEventListener('click', function() {
            noClickCount++;
            
            // Make YES button bigger each time NO is clicked
            const newSize = 1 + (noClickCount * 0.3);
            const newPadding = 15 + (noClickCount * 5);
            const newFontSize = 1.2 + (noClickCount * 0.2);
            
            yesBtn.style.transform = `scale(${newSize})`;
            yesBtn.style.padding = `${newPadding}px ${newPadding + 15}px`;
            yesBtn.style.fontSize = `${newFontSize}rem`;
            
            // Shake the NO button
            noBtn.style.animation = 'shake 0.5s ease-in-out';
            setTimeout(() => {
                noBtn.style.animation = '';
            }, 500);
        });

        // Handle YES button click
        yesBtn.addEventListener('click', function() {
            // Hide buttons and show success message
            buttons.classList.add('hidden');
            successMessage.style.display = 'block';
            
            // Create celebration effect
            createCelebration();
            
            // Play success sound (if you want to add audio)
            // You can uncomment this if you add an audio file
            // const audio = new Audio('celebration.mp3');
            // audio.play();
        });

        // Create confetti celebration
        function createCelebration() {
            const colors = ['#ff6b6b', '#4ecdc4', '#45b7d1', '#96ceb4', '#ffeaa7', '#dda0dd', '#98d8c8'];
            
            for (let i = 0; i < 100; i++) {
                setTimeout(() => {
                    createConfetti(colors[Math.floor(Math.random() * colors.length)]);
                }, i * 30);
            }
        }

        function createConfetti(color) {
            const confetti = document.createElement('div');
            confetti.className = 'confetti';
            confetti.style.left = Math.random() * 100 + '%';
            confetti.style.background = color;
            confetti.style.animationDelay = Math.random() * 2 + 's';
            confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
            celebration.appendChild(confetti);
            
            // Remove confetti after animation
            setTimeout(() => {
                confetti.remove();
            }, 5000);
        }

        // Add shake animation for NO button
        const style = document.createElement('style');
        style.textContent = `
            @keyframes shake {
                0%, 100% { transform: translateX(0); }
                25% { transform: translateX(-5px); }
                75% { transform: translateX(5px); }
            }
        `;
        document.head.appendChild(style);
    </script>
</body>
</html>
