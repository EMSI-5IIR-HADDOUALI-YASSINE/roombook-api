# RoomBook API

Gestion des réservations des salles de l'école (TP DevOps, EMSI).

- Une salle ne peut pas être réservée deux fois sur des créneaux qui se chevauchent.
- Le nombre de participants ne peut pas dépasser la capacité de la salle.

```bash
mvn clean verify
java -jar target/roombook-api-1.0.0-SNAPSHOT.jar
```
Intégration continue : GitHub Actions (.github/workflows/ci.yml).
