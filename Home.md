<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page d'accueil</title>
</head>
<body>
    <h1>Bienvenue sur notre site</h1>
    <button type="button" id="Btn1">admin</button><br>
    <button type="button" id="Btn2">tableau</button><br>
    <script>
        document.getElementById("Btn1").addEventListener("click", function(event) {
            event.preventDefault(); // Empêche le formulaire d'être soumis
            window.location.href = "/codE"; // Rediriger vers /codE
        });
        document.getElementById("Btn2").addEventListener("click", function(event) {
            event.preventDefault(); // Empêche le formulaire d'être soumis
            window.location.href = "/visiteur"; // Rediriger vers /codE
        });
    </script>
</body>
</html>

