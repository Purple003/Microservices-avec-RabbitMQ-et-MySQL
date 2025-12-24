# Microservices avec RabbitMQ et MySQL

## Description
Ce TP comporte deux mini-projets :
1. **Producer/Consumer JSON** : communication simple via RabbitMQ.
2. **Producer → RabbitMQ → Consumer + MySQL** : persistance des données dans une base MySQL.

---

## Tâche 1 – Mini-projet 1 : Producer/Consumer JSON
- **Producer** : projet `spring-rabbitmq-producer` (port 8123).
  - Dépendances : Spring Web, Spring for RabbitMQ, Lombok.
  - Endpoint `/publish` pour envoyer un `CustomMessage`.
- **Consumer** : projet `spring-rabbitmq-consumer` (port 8223).
  - Dépendances : Spring for RabbitMQ, Lombok.
  - Listener RabbitMQ qui affiche les messages reçus.

### Screens

- <img width="1735" height="304" alt="Screenshot 2025-12-22 105723" src="https://github.com/user-attachments/assets/bf205bc3-bc3e-4bcc-a39b-128e4c438ac0" />
- <img width="1735" height="304" alt="Screenshot 2025-12-22 105723" src="https://github.com/user-attachments/assets/b0fce397-d06e-4459-befc-da7a0ded7b82" />


---

## Tâche 2 – Mini-projet 2 : Producer → RabbitMQ → Consumer + MySQL
- **Producer** : projet `microservices-messaging-producer` (port 8081).
  - Dépendances : Spring Web, Spring for RabbitMQ, Lombok.
  - Endpoint `/api/produce` pour envoyer un `User`.
- **Consumer** : projet `microservices-messaging-consumer` (port 8080).
  - Dépendances : Spring Data JPA, MySQL Driver, Spring for RabbitMQ, Lombok.
  - Listener RabbitMQ qui persiste les `User` dans la base `testdb`.

### Screens
<img width="1383" height="763" alt="Screenshot 2025-12-24 092910" src="https://github.com/user-attachments/assets/24806508-28d0-430f-bf2d-4b1a414be14d" />
<img width="1173" height="654" alt="Screenshot 2025-12-24 092948" src="https://github.com/user-attachments/assets/628a2091-affb-46d7-bdd3-658f785b9495" />
<img width="1043" height="861" alt="Screenshot 2025-12-24 093049" src="https://github.com/user-attachments/assets/e4e58707-bd53-42df-b7ee-11a1f65725ed" />
<img width="947" height="386" alt="Screenshot 2025-12-24 093211" src="https://github.com/user-attachments/assets/7c1d225d-c2f3-460e-aaed-707c674b465b" />
<img width="1014" height="756" alt="Screenshot 2025-12-24 093235" src="https://github.com/user-attachments/assets/7dd50f33-26f1-4a26-9bc2-feb995700878" />

---

## Lancement et Test
1. Démarrer RabbitMQ (port AMQP 5672).
2. Démarrer MySQL et créer la base `testdb`.
3. Lancer le Producer (8123 pour Tâche 1, 8081 pour Tâche 2).
4. Lancer le Consumer (8223 pour Tâche 1, 8080 pour Tâche 2).
5. Tester avec Postman :
   ```bash
   POST http://localhost:8081/api/produce
   Body:
   {
     "userId": "1",
     "userName": "aya"
   }
      ```
---

## Réalisé par
- Aya Arroche

## Encadré par
- Mohamed Lachgar
---

   

   

   
