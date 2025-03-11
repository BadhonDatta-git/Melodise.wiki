<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Styled Link with Image</title>
    <style>
        body {
            background-color: #121212;
            color: white;
            font-family: Arial, sans-serif;
        }
        .link-box {
            width: 250px;
            padding: 15px;
            background-color: #1E1E1E;
            border-radius: 8px;
            margin: 20px;
            text-align: left;
        }
        .link-box h3 {
            margin: 0 0 10px;
            font-size: 16px;
        }
        .button-container {
            position: relative;
            display: inline-block;
        }
        .button-container img {
            width: 120px; /* Adjust size as needed */
            cursor: pointer;
        }
        .button-container::after {
            content: "Now";
            display: block;
            position: absolute;
            left: 50%;
            transform: translateX(-50%);
            top: 100%;
            background-color: #4a0b85;
            color: white;
            padding: 5px 10px;
            border-radius: 6px;
            font-size: 12px;
            text-align: center;
            font-weight: bold;
        }
    </style>
</head>
<body>

<div class="link-box">
    <h3>1. Coding Standard</h3>
    <a href="https://github.com/BadhonDatta-git/Melodise/blob/main/resources/SRS.pdf" class="button-container">
        <img src="https://raw.githubusercontent.com/BadhonDatta-git/Melodise/refs/heads/main/resources/Discover_Now.webp" alt="Take a Look">
    </a>
</div>

</body>
</html>
