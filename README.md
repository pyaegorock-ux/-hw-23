# -hw-23<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Designer-Engineer Cooperation</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Roboto', sans-serif;
            padding: 50px;
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .image-container {
            margin-bottom: 20px;
        }

        /* 1. Button Styling based on the Redlines */
        .spec-button {
            height: 22px;              /* size: h22 */
            border-radius: 8px;        /* radius: 8 */
            background-color: #ffffff; /* background: #ffffff */
            border: 1px solid #2f2f2f; /* outline: 1px #2f2f2f */
            color: #2f2f2f;            /* font color: #2f2f2f */
            font-size: 13px;           /* font size: 13px */
            padding: 0 15px;           /* horizontal padding for text */
            cursor: pointer;
            line-height: 20px;         /* center text vertically */
            display: inline-flex;
            align-items: center;
            transition: background 0.2s;
        }

        .spec-button:hover {
            background-color: #f0f0f0;
        }

        /* 2. Detailed info styling (hidden by default) */
        #info-box {
            display: none;
            margin-top: 20px;
            padding: 15px;
            border: 1px solid #ddd;
            background-color: #f9f9f9;
            width: 450px;
            font-size: 13px;
        }
    </style>
</head>
<body>

    <div class="image-container">
        <img src="https://via.placeholder.com/450x240" alt="Sample Image" style="display: block;">
        
        <div style="margin-top: 10px; text-align: right;">
            <button class="spec-button" onclick="toggleInfo()">查看資訊</button>
        </div>
    </div>

    <div id="info-box">
        <strong>Detailed Information:</strong>
        <p>File Name: 20171012_1.jpg<br>
           Resolution: 450x240<br>
           Category: Landscape</p>
    </div>

    <script>
        function toggleInfo() {
            var info = document.getElementById("info-box");
            if (info.style.display === "none" || info.style.display === "") {
                info.style.display = "block";
            } else {
                info.style.display = "none";
            }
        }
    </script>

</body>
</html>
