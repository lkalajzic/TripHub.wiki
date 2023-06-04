# PERT Chart and Task Schedule

## PERT Chart
The red line shows critical path

![PERT Chart](https://github.com/lkalajzic/TripHub/assets/128607123/c07337df-522b-4eb7-b7ac-d1ee77f34a77)

## Task Schedule

| Task | Letter | Dependencies | Duration (weeks) |
|------|-|--------------|-----------------|
| 1. Creating Design | A | - | 2 |
| 2. Integrating Design into Front-end Codebase | B | A | 2 |
| 3. Implementing React Components | C | A,B | 2 |
| 4. Implementing Authentication and Authorization Mechanisms | D | A | 1 |
| 5. Developing API Endpoints using MERN Stack | E | D | 1 |
| 6. Integrating Payment Gateways into Back-end | F | D | 2 |
| 7. Implementing Authentication and Authorization Mechanisms | G | D | 1 |
| 8. Integration and Testing | H | C,G | 1 |
| 9. Deployment and Presentation | I | H | 1 |