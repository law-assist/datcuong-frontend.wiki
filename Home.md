# DACN-242 Frontend
This repository is the frontend source code of Law-assist project for DACN 242. It notable development features are:
- ***React/Nextjs*** framework
- ***Tailwind*** CSS module
- ***SASS*** - CSS preprocessors
- Formatting with ***Eslint***
- ***Zod*** validation schema
- Fetching data using ***Axios***
- ***NextAuth*** authentication
## Branches Overview
- `main` is the **stable, production-ready** version to be deployed. Its submodules' branch will also be the deployment-ready branch of its respective repository.
- `dev` is the **development** branch for the whole project. It will use docker-compose to configure a dev environment for all submodule repos, each in their own dev container, including a database container. Its submodules' branch can be any feature, development branches of its childrens.

    ‼️***For guideline on development, please check the documentation on ***`dev`*** branch***
  
- feature branches: for implementing new feature added to frontend

## Clone the repository
Use the following command to clone the repository to the current directory
```
git clone https://github.com/law-assist/DACN-242-frontend.git
```
