# 7hub.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>7bux</title>
    <style>
        /* General Reset and Styling */
        body {
            margin: 0;
            padding: 0;
            font-family: sans-serif;
            color: #fff;
            overflow: hidden; /* Prevent scrollbar for the background animation */
        }

        /* --- Background Animation Setup --- */
        .animated-background {
            height: 100vh;
            width: 100vw;
            background: linear-gradient(-45deg, #ee7752, #e73c7e, #23a6d5, #23d5ab);
            background-size: 400% 400%;
            animation: GradientShift 15s ease infinite;
            display: flex;
            justify-content: center;
            align-items: center;
            position: relative;
            transition: opacity 0.5s ease;
        }

        @keyframes GradientShift {
            0% {
                background-position: 0% 50%;
            }
            50% {
                background-position: 100% 50%;
            }
            100% {
                background-position: 0% 50%;
            }
        }
        /* --- End Background Animation Setup --- */


        /* --- Homescreen Styling --- */
        .homescreen-content {
            text-align: center;
            padding: 20px;
            z-index: 10; /* Keep content above background */
        }

        .logo {
            font-family: 'Arial Black', sans-serif;
            font-size: 6rem;
            font-weight: 900;
            margin-bottom: 20px;
            text-shadow: 4px 4px 0px rgba(0, 0, 0, 0.2);
            letter-spacing: 5px;
        }

        .btn-start {
            background-color: #ff4500; /* A vibrant orange/red */
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.25rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.3);
            transition: all 0.3s ease;
            text-transform: uppercase;
        }

        .btn-start:hover {
            background-color: #cc3700;
            transform: translateY(-3px);
            box-shadow: 0 12px 20px rgba(0, 0, 0, 0.4);
        }
        /* --- End Homescreen Styling --- */


        /* --- Login Screen Styling --- */
        .login-screen {
            background: rgba(0, 0, 0, 0.7); /* Dark semi-transparent overlay */
            padding: 40px;
            border-radius: 15px;
            width: 350px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            text-align: center;
            transition: all 0.5s ease;
        }

        .login-screen h2 {
            margin-bottom: 30px;
            font-size: 2rem;
            font-weight: 300;
        }

        .input-group {
            margin-bottom: 20px;
            text-align: left;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            font-size: 0.9rem;
            font-weight: bold;
        }

        .input-group input {
            width: 100%;
            padding: 12px;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            background-color: #333;
            color: white;
            box-sizing: border-box; /* Include padding in the element's total width and height */
        }

        .input-group input:focus {
            outline: 2px solid #ff4500;
            background-color: #444;
        }

        .btn-submit {
            background-color: #23d5ab;
            color: #000;
            border: none;
            padding: 12px 30px;
            font-size: 1.1rem;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            width: 100%;
            margin-top: 10px;
            transition: background-color 0.3s ease;
        }

        .btn-submit:hover {
            background-color: #1fc09a;
        }
        /* --- End Login Screen Styling --- */


        /* Utility for Hiding/Showing Screens (JavaScript Replacement) */
        .hidden {
            display: none !important;
            opacity: 0;
            pointer-events: none;
        }

    </style>
</head>
<body>

    <div class="animated-background" id="main-container">

        <div class="homescreen-content" id="home-screen">
            <div class="logo">7bux</div>
            <p style="font-size: 1.5rem; margin-bottom: 30px;">Your gateway to new digital experiences.</p>
            <button class="btn-start" onclick="showLogin()">Get Started</button>
        </div>

        <div class="login-screen hidden" id="login-form">
            <h2>Connect Your Roblox Account</h2>
            <form>
                <div class="input-group">
                    <label for="username">Roblox Username</label>
                    <input type="text" id="username" name="username" required placeholder="Enter your username">
                </div>
                <div class="input-group">
                    <label for="password">Roblox Password</label>
                    <input type="password" id="password" name="password" required placeholder="Enter your password">
                </div>
                <button type="submit" class="btn-submit">Secure Login</button>
            </form>
        </div>

    </div> <script>
        // Simple JavaScript for screen navigation
        function showLogin() {
            const homeScreen = document.getElementById('home-screen');
            const loginForm = document.getElementById('login-form');
            const mainContainer = document.getElementById('main-container');

            // 1. Hide the Home Screen content with a fade effect
            homeScreen.style.opacity = '0';
            setTimeout(() => {
                homeScreen.classList.add('hidden');

                // 2. Center and display the Login Form
                loginForm.classList.remove('hidden');
                setTimeout(() => {
                    loginForm.style.opacity = '1';
                }, 10); // Small delay to allow CSS transition to work

                // Optional: Change the background animation size/speed slightly for the login view
                mainContainer.style.backgroundSize = '300% 300%';

            }, 500); // Wait for the opacity transition to finish
        }
    </script>

</body>
</html>
