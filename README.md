<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Learning Progress</title>

    <link rel="stylesheet" href="style.css">

</head>


<body>


    <nav>
        <a href="index.html">🏠 Home</a>
        <a href="topics.html">📚 Topics</a>
        <a href="quiz.html">📝 Quiz</a>
        <a href="progress.html">📊 Progress</a>
    </nav>


    <h1>📊 Learning Progress</h1>


    <button onclick="toggleTheme()">
        🌙 Dark / ☀️ Light Mode
    </button>


    <h2 id="count"></h2>


    <ul id="progressList"></ul>


    <h2 id="percentage"></h2>


    <div class="progress-container">

        <div id="progressBar"></div>

    </div>


    <h2 id="message"></h2>


    <br>


    <a href="topics.html">
        ⬅ Back to Topics
    </a>


    <script src="script.js"></script>


    <script>

        let topics = [

            "Character String Types",
            "User Defined Types",
            "Ordinal Types",
            "Type Checking"

        ];


        let completed = 0;


        let list = document.getElementById("progressList");


        topics.forEach(function (topic) {


            let li = document.createElement("li");


            if (localStorage.getItem(topic) === "completed") {

                li.innerHTML = topic + " ✅";

                completed++;

            }

            else {

                li.innerHTML = topic + " ❌";

            }


            list.appendChild(li);


        });


        document.getElementById("count").innerHTML =
            "Completed Topics: " + completed + " / 4";


        let percent = (completed / 4) * 100;


        document.getElementById("percentage").innerHTML =
            "Progress: " + percent + "%";


        document.getElementById("progressBar").style.width =
            percent + "%";


        if (percent == 100) {

            document.getElementById("message").innerHTML =
                "🏆 Excellent! All Topics Completed!";

        }

        else if (percent >= 50) {

            document.getElementById("message").innerHTML =
                "🎉 Great Work! Keep Learning.";

        }

        else {

            document.getElementById("message").innerHTML =
                "🚀 Start Learning More Topics.";

        }


    </script>


</body>

</html>
