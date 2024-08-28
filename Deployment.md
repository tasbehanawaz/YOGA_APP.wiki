The deployment process started with a simple setup using Heroku and Netlify, which was ideal for rapid development and deployment. However, as the application's database expanded, transitioning to Google Cloud became necessary to handle the database and provide better scalability. This migration, including moving the SQL database, resulted in a more scalable and efficient backend, capable of supporting the application's long-term growth.

**Frontend Deployment on Netlify**:
The application's frontend was deployed on Netlify, a platform known for its ease of use and integration with Git repositories. The deployment process on Netlify included the following steps:
- Source Code Management: The frontend code was managed in a Git repository on GitHub.
- Automated Build and Deployment: Netlify was connected to the Git repository, enabling automatic builds and deployments whenever changes were pushed. The platform compiled the code and served it through a global Content Delivery Network (CDN), making the application highly accessible and performant.

**Initial Backend Deployment on Heroku**:
The backend was initially deployed on Heroku, a cloud platform that simplifies the deployment and management of applications.
- Source Code Management: Similar to the frontend, the backend code was managed in a Git repository.
- Heroku Deployment: Using the Heroku CLI, the backend was deployed by pushing code to the Heroku platform. Heroku automated the provisioning of infrastructure, managed environment variables, and handled API requests from the front end.

Limitations: Due to the database being saved on the University Raptor and Heroku not connecting to the VPN, the database wasn't connecting to Heroku and was experiencing timeouts due to the time delay from the local backend.

**Transition and Final Backend Deployment on Google Cloud**:
To overcome the limitations of Heroku, the backend was migrated to Google Cloud, which offers more robust infrastructure and scalability options.
- Google Cloud Setup: The migration involved setting up a Google Cloud project, configuring necessary APIs, and selecting appropriate deployment services.
- Enhanced Performance: The move to Google Cloud provided greater flexibility, better performance under high loads, and more control over the deployment environment.

**SQL Database Migration**:
In conjunction with the backend migration, the SQL database, initially hosted on Kent Raptor was also migrated to Google Cloud.
- Google Cloud SQL: During the migration, the database was moved to Google Cloud SQL, a fully managed relational database service. This migration provided better integration with the backend on Google Cloud and allowed for greater scalability, performance tuning, and disaster recovery options. Additionally, Google Cloud provides logs of API calls from the backend and offers a free trial with £234 credits.

<a href="https://yogaposesapp.netlify.app/">Yoga App Website</a>

<figure style="display: inline-block; margin-right: 10px; margin-bottom: 20px;">
    <img src="https://github.com/user-attachments/assets/cccc8db2-362f-4078-8404-4885ea82b64f" alt="diagram of the deployment" width="450">
    <figcaption>Diagram of the deployment</figcaption>
</figure>

<figure style="display: inline-block; margin-right: 10px; margin-bottom: 20px;">
    <img src="https://github.com/user-attachments/assets/8243d694-ecde-4696-b3b9-235d16f3b616" alt="Google Cloud logs" width="450">
    <figcaption>Google Cloud logs</figcaption>
</figure>

<figure style="display: inline-block; margin-right: 10px; margin-bottom: 20px;">
    <img src="https://github.com/user-attachments/assets/80c5b769-0e8e-4145-862a-47ab8d13897f" alt="deployment on Netlify" width="450">
    <figcaption>Deployment on Netlify</figcaption>
</figure>

<figure style="display: inline-block; margin-right: 10px; margin-bottom: 20px;">
    <img src="https://github.com/user-attachments/assets/7c244893-1c1f-4bb0-bede-c4df35c25e11" alt="Yoga App Google Cloud Overview" width="450">
    <figcaption>Yoga App Google Cloud Overview</figcaption>
</figure>



