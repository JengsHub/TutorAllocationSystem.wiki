# Overview
The application is a three-tier web app with a front end React that communicates via REST API to a backend Node.js Express server and the data is stored using PostgreSQL database. For more information on the choice of technology, you can refer to these 2 technical reports: 
* [Technical_Report_1_Clayton_Team](uploads/f461617b0e2dbf8169d3834c46be9607/Technical_report_1__Clayton_.docx)
* [Technical_Report_1_Malaysia_Team](uploads/726f42d9889fe7b5e4cf114fdd4f2699/Technical_Report_1__Malaysia_.docx)


The architecture is designed based on the domain structure which you can check out [here](domain-structure).

# Backend
## Tech stack
* Database: PostsgreSQL
* ORM: [TypeORM](https://typeorm.io/)
* Language: Node.js + TypeScript + Express
* Testing: Jest
* Passport.js for Google OAuth and authentication

## Package diagram
![image](uploads/c6e63c9b492010bce2a17c96415a6f40/image.png)

## Database schema
![activity](uploads/b72ca9db2cb340057921aa900f58fecd/activity.png)

# Frontend
## Tech stack
* React + TypeScript
* Material-UI

## Package diagram
![image](uploads/2c7710432572d9c746d964fa61f172c4/image.png)