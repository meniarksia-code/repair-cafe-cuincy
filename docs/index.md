title: Accueil
---

<div class="hero" markdown>

# Ne jetez plus, réparons ensemble

Le Repair Café de Cuincy est un atelier gratuit où des bénévoles vous aident à réparer vos objets du quotidien.

[Voir le prochain atelier](#prochain-atelier){ .md-button .md-button--primary }
[Devenir bénévole](rejoindre.md){ .md-button }

</div>

<section class="atelier" id="prochain-atelier" markdown>

<div class="atelier__quand" markdown>
<span class="atelier__label">Prochain atelier</span>
<span class="atelier__jour">2<sup>e</sup> vendredi</span>
<span class="atelier__mois">de chaque mois</span>
</div>

<div class="atelier__infos" markdown>

- :material-calendar-month: **Date :** <span id="prochaine-date">2ᵉ vendredi du mois</span>
- :material-clock-outline: **Horaires :** 17h30-19H30
- :material-map-marker: **Lieu :** Salle d'Aoust, Cuincy, 137 rue Pasteur
- :material-hand-coin: **Prix :** gratuit, participation libre

<script>
(function () {
  function deuxiemeVendredi(annee, mois) {
    const premier = new Date(annee, mois, 1);
    const decalage = (5 - premier.getDay() + 7) % 7; // 5 = vendredi
    return new Date(annee, mois, 1 + decalage + 7);
  }

  const aujourdhui = new Date();
  aujourdhui.setHours(0, 0, 0, 0);

  let date = deuxiemeVendredi(aujourdhui.getFullYear(), aujourdhui.getMonth());
  if (date < aujourdhui) {
    date = deuxiemeVendredi(aujourdhui.getFullYear(), aujourdhui.getMonth() + 1);
  }

  document.getElementById("prochaine-date").textContent =
    date.toLocaleDateString("fr-FR", {
      weekday: "long", day: "numeric", month: "long", year: "numeric"
    });
})();
</script>

[Comment venir](rejoindre.md){ .md-button .md-button--primary }

</div>

</section>

## Comment ça marche

<div class="grid cards" markdown>

- :material-bag-personal: **Vous apportez votre objet**

    Petit électroménager, vêtement, vélo, jouet, ordinateur… tant que vous pouvez le porter.

- :material-wrench: **On le répare avec vous**

    Un bénévole vous guide. Vous participez, vous comprenez la panne et vous apprenez.

- :material-recycle: **Il repart en état de marche**

    Chaque objet réparé est un objet de moins à la poubelle, et de l'argent économisé.

</div>

## 🧵 Atelier couture du repair café

Une retouche ou une réparation ? Réservez votre créneau
**au plus tard 48 h avant** le repair café.
Seuls les créneaux encore disponibles sont affichés.

  <!-- Google Calendar Appointment Scheduling begin -->
<iframe src="https://calendar.google.com/calendar/appointments/schedules/AcZssZ3vuqwEaEeOdU83Cq6xEPFzWTmLoZDkj-EcDdIvckJJyfx5GxgkPOhzFGSCM3WXljAhHXW-EhSs?gv=true" style="border: 0" width="100%" height="600" frameborder="0"></iframe>
<!-- end Google Calendar Appointment Scheduling -->
 

<p>
  <a href=https://calendar.app.google/4bkdM3eTcqjywmEk8 target="_blank" rel="noopener">
    Le calendrier ne s'affiche pas ? Réservez ici
  </a>
</p>

<small>
Les informations saisies (nom, e-mail, objet à réparer) sont transmises
via Google Agenda et servent uniquement à organiser l'atelier.
En cas d'empêchement, merci d'annuler votre créneau.
</small>

## À l'atelier

<div class="galerie" markdown>

<figure markdown>
![Des bénévoles réparent des objets autour des tables de l'atelier](assets/atelier-1.jpg){ loading=lazy }
<figcaption>Chacun s'installe à une table, loupe et outils à portée de main.</figcaption>
</figure>

<figure markdown>
![Un bénévole démonte une tondeuse électrique pour la réparer](assets/atelier-2.jpg){ loading=lazy }
<figcaption>Même une tondeuse trouve sa seconde vie.</figcaption>
</figure>

</div>

## Besoin d'un coup de main avant de venir ?

Consultez nos [tutos de réparation](tutos/index.md) pour les pannes les plus courantes, ou lisez la [FAQ](faq.md).

</div>
