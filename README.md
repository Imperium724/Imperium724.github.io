<!DOCTYPE html>
<html>
<head>
    <title>Blood Strike Clan Application</title>

    <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>

    <script>
        emailjs.init({
            publicKey: "shRHy1qhfc2dQZeFc"
        });

        function sendForm() {

            const params = {
                player_name: document.getElementById("name").value,
                player_id: document.getElementById("playerId").value,
                level: document.getElementById("level").value,
                rank: document.getElementById("rank").value,
                focus: document.getElementById("focus").value,
                weapon: document.getElementById("weapon").value,
                reason: document.getElementById("reason").value
            };

            emailjs.send(
                "service_1oyg0ra",
                "template_qee3779",
                params
            )
            .then(function() {
                alert("Application submitted successfully!");
                document.getElementById("clanForm").reset();
            })
            .catch(function(error) {
                alert("Failed to send application.");
                console.log(error);
            });
        }
    </script>
</head>

<body style="background-color:red; font-family:Arial; color:white; padding:20px;">

    <h2>Blood Strike Clan Application Form</h2>

    <form id="clanForm">

        <label>Player Name:</label><br>
        <input type="text" id="name" required><br><br>

        <label>Player ID:</label><br>
        <input type="text" id="playerId" required><br><br>

        <label>Level:</label><br>
        <input type="number" id="level" min="1" required><br><br>

        <label>Rank:</label><br>
        <select id="rank" required>
            <option value="">Select Rank</option>
            <option>Diamond</option>
            <option>Master</option>
            <option>Legend</option>
            <option>Mythic</option>
        </select><br><br>

        <label>Main Focus:</label><br>
        <select id="focus" required>
            <option value="">Select Focus</option>
            <option>BR</option>
            <option>SF</option>
            <option>BR and SF</option>
            <option>Only Casual Modes</option>
        </select><br><br>

        <label>Weapon Focus:</label><br>
        <select id="weapon" required>
            <option value="">Select Weapon Type</option>
            <option>SMG</option>
            <option>Assault Rifle</option>
            <option>Shotgun</option>
            <option>Snipers</option>
        </select><br><br>

        <label>Why do you want to join our clan?</label><br>
        <textarea id="reason" rows="5" cols="40" required></textarea><br><br>

        <button type="button" onclick="sendForm()">
            Submit Application
        </button>

    </form>

</body>
</html>
