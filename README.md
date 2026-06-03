# Imperium724.github.io
<!DOCTYPE html>
<html>
<head>
    <title>Blood Strike Clan Application</title>
</head>
<body>

    <h2>Blood Strike Clan Application Form</h2>

    <form>
        <label>Player Name:</label><br>
        <input type="text" name="player_name" required><br><br>

        <label>Player ID:</label><br>
        <input type="text" name="player_id" required><br><br>

        <label>Level:</label><br>
        <input type="number" name="level" min="1" required><br><br>

        <label>Rank:</label><br>
        <select name="rank" required>
            <option value="">Select Rank</option>
            <option>Diamond</option>
            <option>Master</option>
            <option>Legend</option>
            <option>Mythic</option>
        </select><br><br>

        <label>Age:</label><br>
        <input type="number" name="age"><br><br>

        <label>Country:</label><br>
        <input type="text" name="country"><br><br>

        <label>Main Weapon:</label><br>
        <input type="text" name="weapon"><br><br>

        <label>Average Daily Play Time:</label><br>
        <input type="text" name="playtime"><br><br>

        <label>Why do you want to join our clan?</label><br>
        <textarea name="reason" rows="5" cols="40"></textarea><br><br>

        <input type="submit" value="Submit Application">
    </form>

</body>
</html>
