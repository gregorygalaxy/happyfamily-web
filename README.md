# happyfamily-web

La page qui permet de répondre à une tâche envoyée par happyFamily, sans installer l'appli.

Une seule page, sans compte, sans cookie et sans mesure d'audience. La tâche est chiffrée ; sa clé n'est que dans le lien,
après le `#`, que les navigateurs n'envoient jamais. La clé Supabase visible dans la page est publique par nature : elle ne
donne accès qu'à quelques fonctions, jamais aux données.
