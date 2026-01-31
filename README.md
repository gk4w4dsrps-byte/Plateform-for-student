# Plateform-for-student
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Plateforme Étudiants Madagascar</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f6f8;
      margin: 0;
      padding: 20px;
    }

    h1 {
      color: #0a3d62;
      text-align: center;
    }

    p {
      text-align: center;
      color: #555;
    }

    h2 {
      margin-top: 0;
      color: #0a3d62;
    }

    ul {
      list-style: none;
      padding: 0;
      max-width: 500px;
      margin: 0 auto;
    }

    li {
      background: white;
      margin: 10px 0;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 1px 4px rgba(0,0,0,0.1);
      cursor: pointer;
      text-align: center;
      font-weight: bold;
    }

    li:hover {
      background-color: #e3f2fd;
    }

    #contenu {
      margin-top: 30px;
      background: white;
      padding: 20px;
      border-radius: 8px;
      max-width: 600px;
      margin-left: auto;
      margin-right: auto;
      box-shadow: 0 1px 4px rgba(0,0,0,0.1);
    }
  </style>
</head>

<body>

  <h1>Plateforme Étudiants Madagascar</h1>
  <p>Ressources utiles pour réussir ses études</p>

  <h2 style="text-align:center;">Choisis ta filière</h2>

  <ul>
    <li onclick="choisirFiliere('Informatique')">Informatique</li>
    <li onclick="choisirFiliere('Droit')">Droit</li>
    <li onclick="choisirFiliere('Médecine')">Médecine</li>
    <li onclick="choisirFiliere('Économie')">Économie</li>
  </ul>

  <div id="contenu">
    <p>Sélectionne une filière pour voir les ressources.</p>
  </div>

  <script>
    function choisirFiliere(filiere) {
      let contenu = document.getElementById("contenu");

      if (filiere === "Informatique") {
        contenu.innerHTML = `
          <h2>Informatique</h2>
          <ul>
            <li>Algorithmique</li>
            <li>Programmation</li>
            <li>Base de données</li>
            <li>Réseaux</li>
          </ul>
        `;
      }

      if (filiere === "Droit") {
        contenu.innerHTML = `
          <h2>Droit</h2>
          <ul>
            <li>Droit constitutionnel</li>
            <li>Droit civil</li>
            <li>Droit pénal</li>
          </ul>
        `;
      }

      if (filiere === "Médecine") {
        contenu.innerHTML = `
          <h2>Médecine</h2>
          <ul>
            <li>Anatomie</li>
            <li>Physiologie</li>
            <li>Pathologie</li>
          </ul>
        `;
      }

      if (filiere === "Économie") {
        contenu.innerHTML = `
          <h2>Économie</h2>
          <ul>
            <li>Microéconomie</li>
            <li>Macroéconomie</li>
            <li>Comptabilité</li>
          </ul>
        `;
      }
    }
  </script>

</body>
</html>
